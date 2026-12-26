# RFC: Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
| --- | --- |
| Título | Sistema de Webhooks de Notificação de Pedidos (outbound) |
| Autor | Claudimir, a partir da reunião técnica conduzida por Larissa |
| Status | Em revisão |
| Data | Reunião técnica de quinta-feira, 09:00–09:53. A data de calendário não consta na transcrição. |
| Revisores | Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança) |
| Documentos relacionados | [PRD](PRD.md), [FDD](FDD.md), [ADRs](adrs/), [Tracker](TRACKER.md) |

## 1. Resumo executivo (TL;DR)

Propomos notificar clientes B2B por **webhook de saída** sempre que o status de um pedido mudar, em menos de 10 segundos.

- **Registro do evento.** Grava o evento numa tabela **outbox no MySQL**, na mesma transação da mudança de status.
- **Envio.** Um **worker em processo separado** lê a outbox a cada 2 segundos e envia os eventos.
- **Garantia e assinatura.** A entrega é **at-least-once**, com um identificador de evento para deduplicação, e cada evento é assinado com **HMAC-SHA256** usando uma secret por endpoint.
- **Falhas.** Uma entrega com falha é retentada com **backoff exponencial** por cerca de 15 horas e depois vai para uma **DLQ** com replay manual por ADMIN.
- **Infraestrutura.** Não entra infraestrutura nova, e o desenho segue os padrões do código atual.
- **Prazo.** A estimativa é de 3 sprints, incluindo a revisão de segurança.

## 2. Contexto e problema

**Polling caro dos clientes.** Atlas Comercial, MaxDistribuição e Nova Cargo consultam `GET /orders` periodicamente para descobrir mudanças de status, o que torna a integração lenta e cara para eles. A Atlas indicou que pode migrar para um concorrente se a solução não sair até o fim do trimestre ([09:00] Marcos). Para os clientes, "tempo real" é qualquer coisa abaixo de 10 segundos ([09:02] Marcos).

**Limites técnicos do sistema atual:**
- **Sem mecanismo de notificação.** Não há eventos, filas nem notificação externa.
- **Transação pesada.** A mudança de status (`OrderService.changeStatus`, em `src/modules/orders/order.service.ts`) já roda numa transação pesada, com pedido, histórico e estoque ([09:04] Bruno).
- **Por que não enviar dentro dela.** Uma chamada HTTP ali travaria outros pedidos sempre que um cliente estivesse lento, e não há como desfazer a mudança se o cliente estiver fora do ar ([09:04] Bruno).

## 3. Proposta técnica

### 3.1 Visão geral

```
  API de pedidos                      MySQL                         Worker (processo novo)
 ┌──────────────────────┐     mesma transação      ┌──────────────┐  polling   ┌──────────────┐  HTTPS   ┌─────────┐
 │ mudança de status    │ ───────────────────────▶ │ outbox       │ ─────────▶ │ assina e     │ ───────▶ │ cliente │
 │ (changeStatus)       │                          │ DLQ          │ ◀───────── │ entrega      │          └─────────┘
 └──────────────────────┘                          └──────────────┘  resultado └──────────────┘
           ▲ CRUD de webhooks, histórico e replay admin (API)
```

**Princípios da proposta**

1. **O evento nasce junto com a mudança de status.** Ele é gravado na mesma transação, então se a mudança comitar o evento existe, e se houver rollback ele some ([ADR-001](adrs/ADR-001-outbox-no-mysql.md)).
2. **O envio nunca acontece dentro da transação de pedido.** Fica com um worker em processo próprio, que faz polling ([ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md)).
3. **Falhas não perdem eventos.** São retentadas com backoff e, esgotadas as tentativas, ficam numa DLQ consultável e reprocessável ([ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)).
4. **O cliente consegue confiar na origem.** Cada endpoint tem a sua secret, e a assinatura é HMAC-SHA256 ([ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)).
5. **Duplicatas são esperadas.** O cliente deduplica pelo identificador do evento ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)).
6. **Nada de infraestrutura ou bibliotecas novas.** O webhook é um módulo como os outros ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)).
7. **O evento é uma foto do momento da mudança.** É enxuto e só é criado para quem assinou aquele status ([ADR-007](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md)).

### 3.2 Superfície exposta e acesso

| Capacidade | Acesso | Origem |
| --- | --- | --- |
| Configuração de webhooks (criar, listar, editar, remover) | Qualquer usuário autenticado | [09:36] Marcos, [09:37] Sofia |
| Rotação de secret e histórico de entregas | Qualquer usuário autenticado. Foi **assumido** como extensão do CRUD, porque a reunião não definiu o acesso desses dois. Ver RFC-Q-05 | [09:21] Sofia, [09:34] Marcos |
| Replay da DLQ | Somente `ADMIN`, com registro de quem fez o replay | [09:36] Sofia, [09:36] Larissa |

Os contratos, headers, payload e códigos de erro estão no [FDD](FDD.md) §6 e §7.

## 4. Alternativas consideradas

| ID | Alternativa | Trade-off que motivou o descarte | Origem |
| --- | --- | --- | --- |
| RFC-ALT-01 | Disparar o HTTP de forma síncrona dentro de `changeStatus` | Um cliente lento travaria a mudança de status de outros pedidos. Com o cliente fora do ar, sobraria escolher entre perder o evento e desfazer uma mudança de status válida. | [09:04] Bruno, [09:06] Diego |
| RFC-ALT-02 | Redis Streams ou outra fila externa | Exige subir e operar infraestrutura nova. Para um time pequeno, foi considerado overengineering, já que a outbox no MySQL resolve. | [09:07] Larissa, [09:07] Diego |
| RFC-ALT-03 | Trigger no MySQL para acordar o worker | O MySQL não tem `LISTEN/NOTIFY`, e a trigger só executa SQL. Avisar o worker exigiria improvisos, e o polling de 2 s já atende a meta. | [09:09] Bruno, [09:09] Diego |
| RFC-ALT-04 | Worker dentro do processo da API | Se a API reiniciar, o worker cai junto. | [09:11] Diego |
| RFC-ALT-05 | Retry indefinido | Eventos ficariam pendurados para sempre se o cliente sumisse. | [09:15] Diego |
| RFC-ALT-06 | Só 3 tentativas | Seriam 3 tentativas em cerca de 30 minutos, o que não cobre indisponibilidades de 2 h, como uma manutenção planejada. | [09:16] Bruno, [09:16] Diego |
| RFC-ALT-07 | Marcar falhas definitivas como `failed` na outbox, sem DLQ separada | A tabela separada deixa a leitura da outbox mais limpa e guarda evidência para debug e reprocessamento. | [09:17] Larissa, [09:18] Diego |
| RFC-ALT-08 | Secret global da plataforma | Um vazamento exporia todos os clientes. | [09:21] Sofia |
| RFC-ALT-09 | Exactly-once | Exige coordenação dos dois lados e é bem mais complexo. At-least-once com `event_id` resolve a maioria dos casos. | [09:25] Diego |
| RFC-ALT-10 | Montar o payload só no envio, guardando apenas o `order_id` | O evento poderia descrever um estado do pedido posterior à mudança. | [09:51] Bruno, [09:52] Larissa |

## 5. Questões em aberto

### 5.1 Pontos adiados ou não decididos na reunião

| ID | Questão | Situação | Origem |
| --- | --- | --- | --- |
| RFC-Q-01 | **Rate limiting de saída.** Um cliente com 50 pedidos mudando de status num minuto recebe 50 chamadas. | Fora do escopo. A equipe vai observar e decidir depois. | [09:38] Diego, [09:39] Diego, [09:39] Larissa |
| RFC-Q-02 | **Escalar para vários workers.** Perde-se a ordem por pedido. As opções seriam particionar por `order_id` ou usar lock pessimista. | Adiado ("problema do futuro"). Fica registrado como limitação conhecida. | [09:13] Bruno, [09:13] Diego, [09:13] Larissa |
| RFC-Q-03 | **Avisar o cliente por e-mail** quando o webhook dele falhar repetidamente. | Fora desta fase. Pode entrar na próxima, depois de medir o impacto. | [09:37] Marcos, [09:37] Larissa, [09:38] Marcos |
| RFC-Q-04 | **Arquivar as linhas entregues** da outbox, depois de cerca de 30 dias. | Fora do escopo da feature. | [09:08] Diego |
| RFC-Q-05 | **Restringir as permissões** do CRUD, da rotação e do histórico, hoje abertos a qualquer role autenticada. | "Mais pra frente a gente pode endurecer." | [09:37] Sofia |
| RFC-Q-06 | **Onde vai o `customer_id` no cadastro.** A reunião só fechou que ele **não vem do JWT** e que vai "no body ou no path". | Não decidido. O FDD propõe body na criação e path na listagem (`/customers/:customerId/webhooks`). A proposta precisa ser validada. | [09:32] Larissa |

### 5.2 Pontos identificados na análise, para a sessão de revisão de design ([09:50] Larissa)

| ID | Questão | Por que importa |
| --- | --- | --- |
| RFC-Q-07 | **Ordem durante as retentativas.** O worker deve segurar os eventos seguintes de um pedido enquanto um anterior aguarda retentativa? | A ordem por `order_id` ([09:12] Diego) só vale sem falhas. Com retry, um PROCESSING pode chegar antes do PAID que falhou. |
| RFC-Q-08 | **Assinatura no grace period e o `X-Timestamp`.** Durante as 24 h de rotação, a plataforma assina com a secret nova, com a antiga ou com as duas? O `X-Timestamp` entra no HMAC? | O HMAC foi decidido só sobre o corpo ([09:22] Sofia). Um `X-Timestamp` ([09:44] Diego) não assinado não serve para detectar replay. |
| RFC-Q-09 | **Contagem de envios.** São 1 envio inicial mais 5 retentativas, ou 5 envios no total? | O cálculo e a divergência estão no [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md). A resposta muda o momento em que o evento vai para a DLQ. |
| RFC-Q-10 | **Armazenamento da secret.** A secret será cifrada no banco? | O HMAC exige a secret original, então ela não pode ficar só como hash. Sofia quer revisar a geração de secret com calma ([09:46] Sofia). |
| RFC-Q-11 | **Evento na criação do pedido.** A criação deve gerar webhook? | `OrderService.create` grava o histórico `null → PENDING`, mas a integração combinada é só em `changeStatus` ([09:40] Bruno). |
| RFC-Q-12 | **Eventos presos.** Como recuperar um evento que estava sendo enviado quando o worker caiu? | Sem recuperação, o evento nunca sai, o que quebra a garantia at-least-once ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)). O FDD §5.2 traz uma proposta. |

## 6. Impacto e riscos

**Impacto em código existente.** No fluxo de pedidos, só muda `OrderService.changeStatus`, que passa a registrar o evento na transação ([09:40] Bruno). O contrato de `PATCH /orders/:id/status` não muda. O restante são acréscimos:
- o novo módulo e o seu registro na aplicação;
- uma migration;
- configuração do worker;
- ajustes de teste.

O impacto arquivo por arquivo está no [FDD](FDD.md) §10.

**Impacto operacional.** Haverá um novo processo para implantar e monitorar, além de carga de polling no MySQL a cada 2 s.

**Riscos principais.** O detalhamento, com probabilidade e impacto, está no [PRD](PRD.md) §10.

| Risco | Mitigação proposta |
| --- | --- |
| Cliente lento ou fora do ar | Timeout, retry com backoff e DLQ ([ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)) |
| Vazamento de secret | Secret por endpoint e rotação com grace period de 24 h ([ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)) |
| Outbox crescendo sem limite | Índices. O arquivamento fica para uma fase futura (RFC-Q-04) |
| Cliente sem deduplicação | Identificador de evento documentado no portal ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)) |
| Worker único parado | Monitoramento do backlog da outbox ([FDD](FDD.md) §9) |
| Prazo da Atlas (fim de novembro) | 3 sprints, com a revisão de segurança da Sofia já reservada ([09:46] Larissa, [09:46] Sofia) |

## 7. Decisões relacionadas

| ADR | Decisão |
| --- | --- |
| [ADR-001](adrs/ADR-001-outbox-no-mysql.md) | Padrão Outbox no MySQL existente |
| [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md) | Worker em processo separado, com polling de 2 s |
| [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) | Retry com backoff exponencial e DLQ em tabela separada |
| [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) | HMAC-SHA256 com secret por endpoint e rotação com grace period de 24 h |
| [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) | Entrega at-least-once com `X-Event-Id` |
| [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) | Reuso dos padrões existentes do projeto |
| [ADR-007](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md) | Payload enxuto em snapshot e filtro de eventos na inserção |
