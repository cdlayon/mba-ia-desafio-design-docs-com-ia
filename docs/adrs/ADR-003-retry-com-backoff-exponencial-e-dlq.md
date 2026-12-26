# ADR-003: Retry com backoff exponencial (1m/5m/30m/2h/12h) e DLQ em tabela separada

## Status

Aceito, com um ponto pendente: a contagem exata de envios será confirmada na revisão de design (RFC-Q-09).

## Metadados

| Campo | Valor |
| --- | --- |
| Data | Reunião técnica de quinta-feira, 09:00–09:53 |
| Participantes da decisão | Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (PM), Sofia (Segurança, no controle de acesso ao replay) |
| Relacionados | [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-006](ADR-006-reuso-dos-padroes-existentes-do-projeto.md) |

## Contexto

- O endpoint do cliente pode estar fora do ar ou lento ([09:14] Larissa).
- Um cliente já ficou duas horas indisponível em manutenção planejada ([09:16] Diego).
- O worker trata como falha qualquer chamada HTTP que não responda em 10 segundos ([09:42] Diego).
- A equipe precisava decidir três coisas: quantas vezes tentar, com que intervalos, e o que fazer com eventos que nunca forem entregues ([09:15] Bruno, [09:17] Larissa).

## Decisão

1. **Backoff exponencial com teto de tentativas.** Depois do teto, a falha é considerada permanente ([09:15] Diego).
2. **Cinco tentativas, com intervalos de 1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas** ([09:15] Diego, [09:17] Diego, [09:17] Larissa).
   - **Como contamos as tentativas:** Diego disse que o total é de "quase 15 horas entre primeira falha e última tentativa" ([09:17] Diego). A soma 1m + 5m + 30m + 2h + 12h dá 14h36 e só fecha se os cinco intervalos vierem **depois** da primeira falha. Por isso, este pacote considera 1 envio inicial mais 5 retentativas.
   - O resumo de Larissa diz "total 5 tentativas" ([09:48] Larissa), o que daria 5 envios no total.
   - As duas leituras divergem. A leitura adotada (1 + 5) é a única coerente com as 15 horas citadas. Ela é a referência deste pacote até a confirmação (RFC-Q-09). Esta ADR é o único lugar com o cálculo, e os outros documentos apontam para cá.
3. **DLQ em tabela separada.** Esgotadas as tentativas, o evento vai para a tabela **`webhook_dead_letter`**, com a payload, o motivo da falha e o timestamp ([09:18] Diego). A linha na outbox fica no estado `FAILED`, um dos quatro estados citados por Diego ([09:08] Diego).
4. **Replay manual.** O reprocessamento é feito por `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente ([09:18] Diego, [09:35] Diego).
   - O endpoint exige role `ADMIN`, com o `requireRole` existente ([09:36] Sofia, [09:36] Larissa).
   - O sistema registra em log quem fez o replay, para auditoria ([09:36] Sofia).

## Alternativas Consideradas

| Alternativa | Por que foi descartada |
| --- | --- |
| Retry indefinido com backoff | O evento ficaria pendurado para sempre se o cliente sumisse ([09:15] Diego). |
| 3 tentativas, mais agressivo | Seriam três tentativas em cerca de 30 minutos. O sistema desistiria antes de o cliente voltar de uma janela de duas horas ([09:16] Bruno, [09:16] Diego). |
| Marcar o evento como `failed` na própria outbox, sem tabela de DLQ | A tabela separada deixa a leitura da outbox principal mais limpa e serve de evidência para debug e reprocessamento ([09:17] Larissa, [09:18] Diego). |

## Consequências

**Positivas**
- Indisponibilidades de algumas horas, como uma manutenção planejada, são absorvidas sem intervenção ([09:16] Diego).
- O teto de tentativas impede eventos pendurados para sempre.
- A DLQ concentra os casos que precisam de atenção humana, com a payload e o motivo da falha.

**Negativas**
- Uma entrega pode atrasar até cerca de 15 horas. Marcos aceitou esse limite, porque "se um cliente meu cair por 15 horas, ele já tá com problema sério dele" ([09:17] Marcos).
- O replay é manual e depende de um ADMIN. Não haverá aviso automático ao cliente, porque notificação por e-mail está fora de escopo nesta fase ([09:37] Larissa).
- Durante as retentativas, um evento posterior do mesmo pedido pode ser entregue antes do anterior. Esse ponto está no RFC, questão RFC-Q-07.

**Trade-off explícito:** a equipe aceita latência alta em falhas prolongadas e trabalho operacional de replay em troca de não perder eventos de clientes com indisponibilidade temporária e de não manter eventos pendurados para sempre.
