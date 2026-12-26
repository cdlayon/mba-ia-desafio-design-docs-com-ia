# ADR-004: Assinatura HMAC-SHA256 com secret por endpoint e rotação com grace period de 24h

## Status

Aceito (implementação sujeita à revisão de segurança da Sofia antes do deploy)

## Metadados

| Campo | Valor |
| --- | --- |
| Data | Reunião técnica de quinta-feira, 09:00–09:53 |
| Participantes da decisão | Sofia (Segurança), Larissa (Tech Lead), Diego, Bruno |
| Relacionados | [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](ADR-006-reuso-dos-padroes-existentes-do-projeto.md) |

## Contexto

- Os webhooks são **apenas de saída**, da plataforma para o cliente ([09:02] Marcos, [09:03] Sofia).
- Os eventos levam dados de pedidos para endpoints fora da infraestrutura da empresa. O cliente precisa validar que a requisição veio da plataforma e que o payload não foi adulterado ([09:19] Sofia).
- Já houve caso de cliente que vazou uma secret no log da própria aplicação ([09:22] Diego).
- O logger do projeto (`src/shared/logger/index.ts`) já mascara campos sensíveis com `redact`, mas `secret` ainda não está na lista `redactPaths`.

## Decisão

1. **Algoritmo HMAC-SHA256.** A assinatura é calculada sobre o corpo da requisição e enviada no header `X-Signature`. É o padrão de mercado, e todo cliente sério tem biblioteca para isso ([09:20] Sofia, [09:22] Sofia).
2. **Secret única por endpoint.** Cada endpoint de webhook cadastrado tem a sua própria secret. Não existe secret global da plataforma ([09:21] Sofia).
   - A secret é gerada pela plataforma e devolvida ao cliente na criação do cadastro ([09:31] Marcos).
3. **Tabela de configuração.** Guarda url, secret, `customer_id` e estado ativo ([09:21] Bruno, [09:21] Sofia).
4. **Rotação pela API.** O cliente pode pedir uma nova secret. A antiga continua válida por **24 horas** em paralelo, para ele migrar os sistemas. Depois disso, a antiga deixa de valer ([09:21] Sofia, [09:22] Sofia).
5. **TLS obrigatório.** A URL do webhook precisa ser `https`. Uma URL `http` é recusada com erro de validação no schema Zod do módulo ([09:23] Sofia).
6. **Revisão de segurança.** Antes do deploy, Sofia tem pelo menos 2 dias úteis para revisar o HMAC e a geração de secret ([09:46] Sofia, [09:49] Sofia).

## Alternativas Consideradas

| Alternativa | Por que foi descartada |
| --- | --- |
| Uma secret global da plataforma para todos os endpoints | Se a secret vazar, todos os clientes ficam expostos ([09:21] Sofia). |
| Aceitar URLs `http` | O payload trafegaria sem criptografia até o cliente. A plataforma recusa com erro de validação ([09:23] Sofia). |

## Consequências

**Positivas**
- O cliente consegue verificar a origem e a integridade de cada evento.
- Um vazamento atinge só um endpoint, e a rotação permite trocar a secret sem parar a integração ([09:22] Diego).
- O mecanismo usa só `node:crypto` (`createHmac('sha256', ...)`) e não precisa de dependência nova.

**Negativas**
- **A secret não pode ser guardada só como hash**, porque o worker precisa do valor original para assinar. Como protegê-la no banco não foi decidido (RFC, questão RFC-Q-10).
- **Assinatura durante o grace period.** Se a antiga "continua válida", não está definido se a plataforma envia uma ou duas assinaturas nesse período (RFC, questão RFC-Q-08).
- **`X-Timestamp` fica fora da assinatura.** O HMAC foi decidido sobre o corpo ([09:22] Sofia). O header enviado no momento do envio ([09:44] Diego) não entra no cálculo, então o cliente não consegue confiar nele para detectar replay. Isso também está na questão RFC-Q-08.
- **Mascarar a secret nos logs (proposta).** A reunião não tratou disso, mas o vazamento citado por Diego ([09:22] Diego) mostra o risco. A proposta, derivada do código, é incluir `*.secret` e `*.previousSecret` em `redactPaths` de `src/shared/logger/index.ts`, para que as secrets não apareçam nos logs da plataforma.

**Trade-off explícito:** a equipe aceita mais complexidade de armazenamento e de rotação em troca de isolar o impacto de um vazamento a um único endpoint.
