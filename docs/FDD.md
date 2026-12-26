# FDD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| Feature | Webhooks de saída para mudanças de status de pedido |
| Status | Pronto para revisão de design (sessão Larissa, Bruno e Diego, [09:50] Larissa) |
| Base | [RFC](RFC.md) e [ADR-001 a ADR-007](adrs/) |
| Código de referência | Repositório atual (Node.js 20, Express 4, Prisma 5.22, MySQL 8, Zod, Pino) |

> **Convenção.** Os itens marcados como **(proposta)** são detalhes de implementação que a reunião não fechou. Eles foram derivados do código ou das decisões tomadas e precisam ser validados na revisão de design. Todo o resto vem da reunião ou do código, com a origem registrada no [Tracker](TRACKER.md).

---

## 1. Contexto e motivação técnica

- **O problema.** Três clientes B2B fazem polling em `GET /orders` para saber se um pedido mudou de status e querem ser notificados em menos de 10 s ([09:00] Marcos, [09:02] Marcos).
- **Onde o status muda.** A única mudança de status pós-criação é `OrderService.changeStatus` (`src/modules/orders/order.service.ts`). Ela é chamada por `PATCH /api/v1/orders/:id/status` (`src/modules/orders/order.routes.ts`) e roda numa transação Prisma que:
  1. lê o pedido com os itens;
  2. valida a transição em `src/modules/orders/order.status.ts`;
  3. debita ou repõe estoque;
  4. atualiza `orders` e insere em `order_status_history`.
- **Por que não enviar de forma síncrona.** Uma chamada HTTP dentro dessa transação travaria outros pedidos e criaria o dilema de dar rollback numa mudança válida ([09:04] Bruno).
- **O que existe hoje.** O projeto não tem filas, eventos nem notificação externa. A feature cria o primeiro fluxo assíncrono do sistema, com outbox transacional e worker separado ([ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md)).

## 2. Objetivos técnicos

| ID | Objetivo técnico | Origem |
| --- | --- | --- |
| FDD-OBJ-01 | Nenhuma mudança de status comitada fica sem o evento correspondente na outbox, e nenhum evento existe para uma mudança que sofreu rollback. | [09:06] Diego, [09:40] Bruno |
| FDD-OBJ-02 | Primeira tentativa de entrega em menos de 10 s depois do commit, com cerca de 2 s esperados pelo polling. | [09:02] Marcos, [09:10] Larissa |
| FDD-OBJ-03 | Um cliente lento ou indisponível nunca afeta a API de pedidos. | [09:04] Bruno |
| FDD-OBJ-04 | Entrega at-least-once, com `X-Event-Id` estável entre retentativas e replays. | [09:24] Diego, [09:25] Diego |
| FDD-OBJ-05 | Toda requisição de saída assinada com HMAC-SHA256, usando a secret do endpoint. | [09:22] Sofia |
| FDD-OBJ-06 | Reuso dos padrões do projeto, sem infraestrutura nova. Por consequência, nenhuma dependência nova de runtime (decisão derivada). | [09:07] Diego, [09:30] Larissa |

## 3. Escopo e exclusões

**Incluído**
- O módulo `src/modules/webhooks/` (novo), com o CRUD de configuração, a rotação de secret, o histórico de entregas e o replay administrativo da DLQ.
- As tabelas `webhook_outbox` e `webhook_dead_letter`, com os nomes citados na reunião ([09:06] Diego, [09:18] Diego), e as tabelas `webhook_endpoints` e `webhook_deliveries` **(proposta: nomes)**.
- A função `publishWebhookEvent(tx, order, fromStatus, toStatus)`, chamada dentro de `changeStatus`.
- O entry-point `src/worker.ts` (novo), com o script `npm run worker` e a lógica em `src/modules/webhooks/webhook.worker.ts` (novo).

**Excluído**

| Item | Origem |
| --- | --- |
| Webhooks de entrada (*inbound*) | [09:02] Marcos |
| Notificação por e-mail quando o webhook falha | [09:37] Larissa |
| Rate limiting de saída (vamos observar antes) | [09:39] Larissa |
| Dashboard visual | [09:40] Larissa |
| Arquivamento de linhas entregues | [09:08] Diego |
| Vários workers em paralelo e ordem global | [09:13] Diego |
| Exactly-once | [09:25] Diego |
| Itens do pedido no payload | [09:43] Diego |
| Webhook na criação do pedido. A integração é só em `changeStatus` ([09:40] Bruno). Ver RFC-Q-11 | [09:40] Bruno |

## 4. Modelo de dados

O modelo segue a convenção de `prisma/schema.prisma`:
- **IDs** são UUID `@db.Char(36)` ([09:51] Larissa).
- **Colunas** ficam em camelCase.
- **Tabelas** usam `@@map` em snake_case.
- **Campos estruturados** ficam em `Json`, como `Customer.address`. A lista de status assinados segue essa forma.

```prisma
enum WebhookOutboxStatus {
  PENDING      // aguardando envio (inclui retentativa agendada)
  PROCESSING   // reservado pelo worker
  DELIVERED    // entregue (2xx)
  FAILED       // tentativas esgotadas; cópia em webhook_dead_letter
}

model WebhookEndpoint {                       // [09:21] Bruno/Sofia: url + secret + customer_id + ativo
  id                      String   @id @default(uuid()) @db.Char(36)
  customerId              String   @db.Char(36)
  url                     String   @db.VarChar(2048)
  events                  Json                          // lista de OrderStatus assinados [09:33] Marcos
  secret                  String   @db.VarChar(255)     // secret atual (ver RFC-Q-10 sobre cifragem)
  previousSecret          String?  @db.VarChar(255)     // secret anterior durante o grace period [09:21] Sofia
  previousSecretExpiresAt DateTime?                     // rotação + 24h
  active                  Boolean  @default(true)
  createdAt               DateTime @default(now())
  updatedAt               DateTime @updatedAt

  customer   Customer           @relation(fields: [customerId], references: [id])
  outbox     WebhookOutbox[]
  deliveries WebhookDelivery[]

  @@index([customerId, active])
  @@map("webhook_endpoints")
}

model WebhookOutbox {
  id            String              @id @default(uuid()) @db.Char(36) // = event_id / X-Event-Id [09:25] Diego
  webhookId     String              @db.Char(36)
  orderId       String              @db.Char(36)
  eventType     String              @db.VarChar(64)                    // "order.status_changed"
  payload       Json                                                   // snapshot [09:52]
  status        WebhookOutboxStatus @default(PENDING)
  attempts      Int                 @default(0)
  nextAttemptAt DateTime            @default(now())
  lockedAt      DateTime?
  lastError     String?             @db.VarChar(500)
  deliveredAt   DateTime?
  createdAt     DateTime            @default(now())
  updatedAt     DateTime            @updatedAt

  webhook    WebhookEndpoint   @relation(fields: [webhookId], references: [id], onDelete: Cascade)
  deliveries WebhookDelivery[]

  @@index([status, nextAttemptAt])   // [09:08] Diego: índice por status (composição com nextAttemptAt: proposta)
  @@index([createdAt])               // [09:08] Diego: índice por created_at
  @@index([orderId])
  @@map("webhook_outbox")
}

model WebhookDelivery {                         // histórico por tentativa [09:34] Marcos
  id           String   @id @default(uuid()) @db.Char(36)
  webhookId    String   @db.Char(36)
  eventId      String   @db.Char(36)
  attempt      Int
  success      Boolean
  httpStatus   Int?
  durationMs   Int
  requestBody  Json
  responseBody String?  @db.Text                // truncado (proposta: 4 KB)
  error        String?  @db.VarChar(500)
  attemptedAt  DateTime @default(now())

  webhook WebhookEndpoint @relation(fields: [webhookId], references: [id], onDelete: Cascade)
  event   WebhookOutbox   @relation(fields: [eventId], references: [id], onDelete: Cascade)

  @@index([webhookId, attemptedAt])
  @@map("webhook_deliveries")
}

model WebhookDeadLetter {                       // [09:18] Diego: payload + motivo + timestamp
  id           String    @id @default(uuid()) @db.Char(36)
  eventId      String    @db.Char(36)         // sem FK: evidência sobrevive à remoção do endpoint
  webhookId    String    @db.Char(36)
  payload      Json
  reason       String    @db.VarChar(500)
  failedAt     DateTime  @default(now())
  replayedAt   DateTime?
  replayedById String?   @db.Char(36)

  @@index([failedAt])
  @@map("webhook_dead_letter")
}
```

A relação inversa `webhooks WebhookEndpoint[]` entra no model `Customer`.

**(proposta) Remoção de endpoint.** `onDelete: Cascade` no endpoint remove os eventos pendentes e o histórico do endpoint apagado. A DLQ não tem FK e preserva a evidência.

## 5. Fluxos detalhados

### 5.1 Criação do evento na outbox (dentro de `changeStatus`)

```
PATCH /api/v1/orders/:id/status
  └─ OrderController.changeStatus → OrderService.changeStatus(id, input, userId)
      └─ prisma.$transaction(async (tx) => {
           order = tx.order.findUnique(...)                       (existente)
           canTransition(from, to) / debitStock / replenishStock  (existente)
           tx.order.update({ status: to })                        (existente)
           tx.orderStatusHistory.create(...)                      (existente)
           publishWebhookEvent(tx, order, from, to)               (NOVO)
             ├─ endpoints = tx.webhookEndpoint.findMany({ customerId, active: true })
             ├─ assinantes = endpoints que contêm `to` em events   (filtro na inserção [09:34])
             ├─ se vazio → return (nenhuma linha) 
             └─ tx.webhookOutbox.createMany(1 linha por assinante, payload snapshot)
           refreshed = tx.order.findUnique(...)                   (existente)
         })
```

1. **Assinatura da função.** `publishWebhookEvent(tx, order, fromStatus, toStatus)` fica em `src/modules/webhooks/webhook.publisher.ts` **(proposta: nome do arquivo)**. Ela recebe o `Prisma.TransactionClient`, que já aparece como `TxClient` em `order.service.ts` ([09:41] Bruno).
2. **Um evento por assinante.** Cada webhook assinante gera uma linha com `id` próprio, que é o `event_id`. Assim o `X-Event-Id` identifica a entrega para aquele endpoint, e o `X-Webhook-Id` diz de qual cadastro ela veio ([09:44] Sofia).
3. **Payload no momento da mudança.** O payload é montado nesta etapa ([ADR-007](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md)), com os valores de `order` já lidos na transação.
4. **Erro derruba a transação.** Qualquer exceção em `publishWebhookEvent` sobe e desfaz a transação inteira, então o status não muda ([09:40] Bruno). O `errorMiddleware` responde 500 `INTERNAL_SERVER_ERROR`.

**Payload (snapshot)**, conforme [09:43] Diego:

```json
{
  "event_id": "8f5d2c1e-3b7a-4f0e-9c4d-2a6b1e7f9a10",
  "event_type": "order.status_changed",
  "timestamp": "2025-11-12T14:03:27.512Z",
  "order_id": "1b2c3d4e-5f60-4718-9a0b-c1d2e3f4a5b6",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
  "total_cents": 18500
}
```

`timestamp` é o instante da mudança, em ISO 8601. Os valores de status são os do enum `OrderStatus` de `prisma/schema.prisma`.

### 5.2 Processamento pelo worker

O worker roda em `src/worker.ts` (novo), iniciado por `npm run worker`. Ele usa a instância `prisma` exportada por `src/config/database.ts`. Essa instância é criada por `createPrismaClient()` ao importar o módulo, então já é própria do processo do worker, com a mesma `DATABASE_URL` ([09:11] Larissa, [09:30] Bruno).

> **Nota de código.** O worker não deve chamar `createPrismaClient()` diretamente. Importar `src/config/database.ts` já executa `export const prisma = createPrismaClient()`, e uma segunda chamada criaria um client ocioso.

```
a cada WEBHOOK_POLL_INTERVAL_MS (2000 ms) [09:09] Diego:
  1. recuperar presos: PROCESSING com lockedAt < agora - 60s → PENDING      (proposta, RFC-Q-12)
  2. lote = PENDING com nextAttemptAt <= agora
            ORDER BY createdAt ASC LIMIT WEBHOOK_BATCH_SIZE                [09:08] Diego
  3. para cada evento, em sequência (preserva ordem por order_id) [09:12] Diego:
     a. UPDATE ... SET status=PROCESSING, lockedAt=agora WHERE id=? AND status=PENDING
        (se 0 linhas afetadas, outro ciclo já pegou; pular)
     b. carregar endpoint (url, secret, previousSecret, active)
     c. se endpoint inativo → DLQ, motivo WEBHOOK_ENDPOINT_INACTIVE      (proposta)
     d. corpo = JSON.stringify(payload); se > 65.536 bytes → DLQ,
        motivo WEBHOOK_PAYLOAD_TOO_LARGE, sem retry                       [09:23] Sofia, [09:24] Diego
     e. assinar HMAC-SHA256(corpo, secret)                               [09:22] Sofia
     f. POST url, timeout 10 s                                           [09:42] Diego
     g. registrar webhook_deliveries (attempt, httpStatus, durationMs, responseBody)
     h. 2xx → DELIVERED, deliveredAt=agora                               (proposta: 2xx = sucesso)
        falha (timeout, rede, não-2xx) → seção 5.3
```

- **Por que o limite de 64KB é checado no worker.** Checar na inserção faria `publishWebhookEvent` lançar um erro dentro de `changeStatus` e desfazer uma mudança de status válida. Isso contraria a premissa de não dar rollback por causa do webhook ([09:04] Bruno). Por isso, o evento grande vai direto para a DLQ com erro explícito e sem truncar ([09:23] Sofia).
- **Desligamento.** O worker trata `SIGINT`/`SIGTERM` no molde de `src/server.ts`, chamando `prisma.$disconnect()` e `process.exit(0)`. **(proposta)** Antes de desconectar, ele para de buscar novos lotes e espera o evento em andamento terminar. O `server.ts` não faz essa espera.

### 5.3 Retry com backoff

Esta seção segue o [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) ([09:17] Diego, [09:17] Larissa):

| Envio | Quando | Atraso acumulado desde a 1ª falha |
| --- | --- | --- |
| Inicial | No primeiro ciclo do worker depois do commit | – |
| Retentativa 1 | 1 min depois da falha | 1 min |
| Retentativa 2 | 5 min depois | 6 min |
| Retentativa 3 | 30 min depois | 36 min |
| Retentativa 4 | 2 h depois | 2 h 36 min |
| Retentativa 5 | 12 h depois | 14 h 36 min |
| Falhou de novo | Vai para a DLQ | – |

Em cada falha:
1. o worker incrementa `attempts`;
2. se `attempts <= 5`, define `status = PENDING` e `nextAttemptAt = agora + BACKOFF[attempts - 1]`, e grava `lastError`;
3. caso contrário, segue para a seção 5.4.

A contagem de envios ainda depende de confirmação (RFC-Q-09). Para implementar, a tabela `BACKOFF = [1m, 5m, 30m, 2h, 12h]` fica como constante única do módulo.

### 5.4 DLQ e replay

1. **Ida para a DLQ.** Numa única transação, o worker grava a linha na outbox como `FAILED`, com `lastError`, e insere em `webhook_dead_letter` o `eventId`, o `webhookId`, o `payload`, o `reason` e o `failedAt` ([09:18] Diego).
2. **Replay.** `POST /api/v1/admin/webhooks/dead-letter/:id/replay`, só para ADMIN ([09:36] Sofia), faz numa transação:
   - valida que a linha da DLQ existe e ainda não foi reprocessada;
   - devolve o evento original na outbox para `PENDING`, com `attempts = 0` e `nextAttemptAt = agora`, **mantendo o mesmo `event_id`** ([09:18] Diego, [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md));
   - preenche `replayedAt` e `replayedById` **(proposta)**;
   - registra o log `webhook_dead_letter_replayed` com o `userId` do ADMIN, para auditoria ([09:36] Sofia).
3. **Endpoint removido.** Se o endpoint tiver sido removido (cascade), o replay responde 404 `WEBHOOK_NOT_FOUND`.

### 5.5 Rotação de secret

`POST /api/v1/webhooks/:id/secret/rotate` **(proposta: caminho)** ([09:21] Sofia):
1. move `secret` para `previousSecret` e grava `previousSecretExpiresAt = agora + 24h`;
2. gera uma nova `secret` com `crypto.randomBytes(32)` em hex **(proposta: tamanho)**;
3. devolve a nova secret uma única vez.

O worker ignora `previousSecret` depois que `previousSecretExpiresAt` passa.

**(proposta, depende de RFC-Q-08)** Enquanto o grace period estiver ativo, o header `X-Signature` leva as duas assinaturas, separadas por vírgula. Assim o cliente consegue validar com a secret antiga ou com a nova.

## 6. Contratos públicos

**Convenções**

- **Base.** Os caminhos ficam sob `/api/v1`, como montado em `src/app.ts`.
- **Autenticação.** Todos os endpoints exigem `Authorization: Bearer <JWT>` (`authenticate`). O replay exige também `requireRole('ADMIN')` ([09:36] Larissa).
- **Erros.** As respostas seguem `{ "error": { "code", "message", "details?" } }` (`src/middlewares/error.middleware.ts`).
- **Listas.** As listagens paginadas seguem `{ data, pagination }` (`src/shared/http/response.ts`).
- **Secret.** A `secret` **nunca** aparece em listagens ou respostas de edição. Ela só é devolvida na criação e na rotação.

### 6.1 `POST /api/v1/webhooks` (criar)

([09:31] Marcos, [09:32] Larissa, [09:23] Sofia)

Request:
```json
{
  "customerId": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
  "url": "https://hooks.atlascomercial.com.br/oms",
  "events": ["SHIPPED", "DELIVERED"]
}
```
Response `201 Created`:
```json
{
  "id": "c0ffee00-1234-4abc-9def-001122334455",
  "customerId": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
  "url": "https://hooks.atlascomercial.com.br/oms",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "3f9a1c...e7b2",
  "createdAt": "2025-11-12T13:00:00.000Z",
  "updatedAt": "2025-11-12T13:00:00.000Z"
}
```

| Status | Quando |
| --- | --- |
| 201 | Criado. A `secret` é gerada pela plataforma ([09:31] Marcos) |
| 400 | `VALIDATION_ERROR`: URL não `https` (detalhe `WEBHOOK_INVALID_URL`), `events` vazio ou inválido (detalhe `WEBHOOK_INVALID_EVENTS`), `customerId` não UUID |
| 401 | `UNAUTHORIZED` |
| 404 | `WEBHOOK_CUSTOMER_NOT_FOUND` |

**Schema Zod** (`webhook.schemas.ts`):
- `url`: `z.string().url().refine(u => u.startsWith('https://'), 'WEBHOOK_INVALID_URL: a URL deve usar https')` ([09:23] Sofia);
- `events`: `z.array(z.nativeEnum(OrderStatus)).min(1)`.

O `customerId` vai no body **(proposta, RFC-Q-06)**. Ele não vem do JWT ([09:32] Larissa).

### 6.2 `GET /api/v1/customers/:customerId/webhooks?page=1&pageSize=20` (listar)

([09:33] Bruno)

Response `200 OK`:
```json
{
  "data": [
    {
      "id": "c0ffee00-1234-4abc-9def-001122334455",
      "customerId": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
      "url": "https://hooks.atlascomercial.com.br/oms",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2025-11-12T13:00:00.000Z",
      "updatedAt": "2025-11-12T13:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

| Status | Quando |
| --- | --- |
| 200 | Lista, possivelmente vazia |
| 400 | `VALIDATION_ERROR`: `customerId` não é UUID |
| 401 | `UNAUTHORIZED` |
| 404 | `WEBHOOK_CUSTOMER_NOT_FOUND` |

**(proposta, RFC-Q-06)** O `customerId` vai no path, uma das duas opções citadas por Larissa ("no body ou no path", [09:32] Larissa).

### 6.3 `PATCH /api/v1/webhooks/:id` (editar)

([09:33] Bruno)

Request (todos os campos opcionais):
```json
{ "events": ["PAID", "SHIPPED", "DELIVERED"], "active": true }
```
Response `200 OK`: o mesmo corpo da listagem, para o item editado, sem a `secret`.

| Status | Quando |
| --- | --- |
| 200 | Atualizado. A mudança vale só para eventos futuros ([ADR-007](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md)) |
| 400 | `VALIDATION_ERROR` (`WEBHOOK_INVALID_URL`, `WEBHOOK_INVALID_EVENTS`) |
| 401 | `UNAUTHORIZED` |
| 404 | `WEBHOOK_NOT_FOUND` |

### 6.4 `DELETE /api/v1/webhooks/:id` (remover)

([09:33] Bruno)

| Status | Quando |
| --- | --- |
| 204 | Removido, sem corpo. Eventos pendentes do endpoint são removidos em cascade **(proposta)** |
| 401 | `UNAUTHORIZED` |
| 404 | `WEBHOOK_NOT_FOUND` |

### 6.5 `POST /api/v1/webhooks/:id/secret/rotate` (rotacionar secret)

([09:21] Sofia)

O request não tem corpo. Response `200 OK`:
```json
{
  "id": "c0ffee00-1234-4abc-9def-001122334455",
  "secret": "9b7e44...0a1d",
  "previousSecretExpiresAt": "2025-11-13T13:00:00.000Z"
}
```

| Status | Quando |
| --- | --- |
| 200 | Nova secret gerada. A anterior vale por mais 24 h |
| 401 | `UNAUTHORIZED` |
| 404 | `WEBHOOK_NOT_FOUND` |
| 409 | `WEBHOOK_SECRET_ROTATION_IN_PROGRESS`: já existe uma secret anterior em grace period **(proposta, para nunca haver mais de duas secrets válidas)** |

### 6.6 `GET /api/v1/webhooks/:id/deliveries` (histórico de entregas)

([09:34] Marcos)

Devolve as **últimas 100** tentativas, da mais recente para a mais antiga, com sucesso ou falha, payload, resposta e tempo de resposta. Response `200 OK`:
```json
{
  "data": [
    {
      "id": "d1e2f3a4-0000-4b5c-8d9e-aabbccddeeff",
      "eventId": "8f5d2c1e-3b7a-4f0e-9c4d-2a6b1e7f9a10",
      "attempt": 1,
      "success": false,
      "httpStatus": 503,
      "durationMs": 812,
      "requestBody": { "event_id": "8f5d2c1e-3b7a-4f0e-9c4d-2a6b1e7f9a10", "event_type": "order.status_changed", "to_status": "SHIPPED" },
      "responseBody": "Service Unavailable",
      "error": "WEBHOOK_DELIVERY_FAILED",
      "attemptedAt": "2025-11-12T14:03:29.101Z"
    }
  ]
}
```

| Status | Quando |
| --- | --- |
| 200 | Histórico, possivelmente vazio |
| 401 | `UNAUTHORIZED` |
| 404 | `WEBHOOK_NOT_FOUND` |

### 6.7 `POST /api/v1/admin/webhooks/dead-letter/:id/replay` (replay da DLQ, somente ADMIN)

([09:18] Diego, [09:36] Sofia)

O request não tem corpo. Response `202 Accepted`:
```json
{ "deadLetterId": "e9d8c7b6-...-a1", "eventId": "8f5d2c1e-3b7a-4f0e-9c4d-2a6b1e7f9a10", "status": "PENDING" }
```

| Status | Quando |
| --- | --- |
| 202 | Evento devolvido à outbox. Ele será enviado no próximo ciclo do worker |
| 401 | `UNAUTHORIZED` |
| 403 | `FORBIDDEN`: usuário sem role `ADMIN` (`requireRole`) |
| 404 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` ou `WEBHOOK_NOT_FOUND` (endpoint removido) |
| 409 | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` **(proposta)** |

### 6.8 Requisição de saída (plataforma → cliente)

```http
POST /oms HTTP/1.1
Host: hooks.atlascomercial.com.br
Content-Type: application/json
X-Event-Id: 8f5d2c1e-3b7a-4f0e-9c4d-2a6b1e7f9a10
X-Webhook-Id: c0ffee00-1234-4abc-9def-001122334455
X-Timestamp: 2025-11-12T14:03:28.004Z
X-Signature: sha256=5d41402abc4b2a76b9719d911017c592...

{"event_id":"8f5d2c1e-...","event_type":"order.status_changed", ...}
```

**Headers** ([09:44] Diego, [09:44] Sofia, [09:45] Diego):
- `X-Event-Id`: UUID do evento, estável entre retentativas e replays;
- `X-Signature`: `HMAC-SHA256(corpo bruto, secret)`, em hex **(proposta: prefixo `sha256=` e formato hex)**;
- `X-Timestamp`: instante do envio;
- `X-Webhook-Id`: id do cadastro;
- `Content-Type: application/json`.

**Semântica**
- **Sucesso.** Qualquer `2xx` **(proposta)**.
- **Falha.** Timeout de 10 s, erro de rede ou status diferente de 2xx gera retry ([09:42] Diego).
- **Duplicatas.** O cliente deve deduplicar pelo `X-Event-Id` ([09:25] Diego).

## 7. Matriz de erros

As classes do módulo ficam em `src/modules/webhooks/webhook.errors.ts` **(proposta)** e herdam de `AppError` (`src/shared/errors/app-error.ts`) ([09:28] Bruno, [09:29] Larissa).

| Código | HTTP | Onde ocorre | Como chega | Ação |
| --- | --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | 404 | PATCH, DELETE, rotate, deliveries e replay com endpoint removido | `AppError`, via `errorMiddleware` | Corrigir o id ([09:28] Bruno) |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | POST `/webhooks` | `AppError` | Informar um `customerId` existente |
| `WEBHOOK_INVALID_URL` | 400 | POST e PATCH com URL não `https` ou inválida | `VALIDATION_ERROR`, com detalhe `{ path: "url", message: "WEBHOOK_INVALID_URL: ..." }` | Cadastrar uma URL `https` ([09:23] Sofia, [09:28] Bruno) |
| `WEBHOOK_INVALID_EVENTS` | 400 | POST e PATCH com `events` vazio ou status inexistente | `VALIDATION_ERROR`, com detalhe | Informar ao menos um `OrderStatus` válido |
| `WEBHOOK_SECRET_ROTATION_IN_PROGRESS` | 409 | Rotate durante um grace period ativo **(proposta)** | `AppError` | Aguardar o fim das 24 h |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Replay | `AppError` | Corrigir o id |
| `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | Replay repetido **(proposta)** | `AppError` | Consultar o histórico de entregas |
| `WEBHOOK_SECRET_REQUIRED` | – | Worker: endpoint sem secret válida, por inconsistência de dados | Log `error` e DLQ com `reason` | Investigar o cadastro e rotacionar a secret ([09:28] Bruno) |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | – | Worker: corpo acima de 64 KB | Log `error` e DLQ sem retry | Investigar a origem do evento ([09:23] Sofia, [09:24] Larissa) |
| `WEBHOOK_DELIVERY_TIMEOUT` | – | Worker: sem resposta em 10 s | `webhook_deliveries.error` e retry | Automático ([09:42] Diego) |
| `WEBHOOK_DELIVERY_FAILED` | – | Worker: status diferente de 2xx ou erro de rede | `webhook_deliveries.error` e retry | Automático |
| `WEBHOOK_ENDPOINT_INACTIVE` | – | Worker: endpoint desativado depois da inserção **(proposta)** | DLQ | Reativar o endpoint e fazer o replay |
| `WEBHOOK_RETRIES_EXHAUSTED` | – | Worker: 5ª retentativa falhou | DLQ | Replay manual por ADMIN ([09:18] Diego) |

**Notas sobre o código existente**
- **`NotFoundError` fixa o código.** Em `src/shared/errors/http-errors.ts`, o código é sempre `'NOT_FOUND'`. Por isso, `WEBHOOK_NOT_FOUND` e os outros 404 do módulo usam classes próprias que herdam de `AppError`.
- **Zod sempre vira `VALIDATION_ERROR`.** `src/middlewares/validate.middleware.ts` converte qualquer `ZodError` em `VALIDATION_ERROR`. As validações feitas no schema, como a regra `https` pedida por Sofia, levam o código `WEBHOOK_*` dentro de `details[].message`. Expor o código no nível de `error.code` exigiria tirar a regra do Zod e contradiria [09:23] Sofia.
- **Erros comuns já existem.** `UNAUTHORIZED` e `FORBIDDEN` continuam vindo de `src/middlewares/auth.middleware.ts`.

## 8. Estratégias de resiliência

| Mecanismo | Valor | Origem |
| --- | --- | --- |
| Timeout por chamada | 10 s, com `AbortSignal.timeout(10_000)` no `fetch` nativo do Node 20 | [09:42] Diego |
| Retentativas | 5, com backoff de 1m, 5m, 30m, 2h e 12h | [09:17] Larissa |
| Fallback final | DLQ em `webhook_dead_letter` e replay manual por ADMIN. **Não** há e-mail nem outro canal nesta fase | [09:18] Diego, [09:37] Larissa |
| Isolamento | O worker roda em processo próprio, e o envio nunca acontece dentro da transação de pedido | [09:11] Diego, [09:04] Bruno |
| Polling | 2 s, um único worker e lotes pequenos (**proposta: 20 eventos**) | [09:09] Diego, [09:08] Diego |
| Limite de payload | 64 KB. O evento é rejeitado, nunca truncado | [09:24] Larissa |
| Concorrência | Reserva condicional (`UPDATE ... WHERE status = PENDING`), que evita envio duplo se um ciclo atrasar. Não habilita vários workers, que continuam adiados (RFC-Q-02) | **(proposta)** |
| Eventos presos | `PROCESSING` com `lockedAt` acima de 60 s volta para `PENDING` | **(proposta, RFC-Q-12)** |
| Desligamento | `SIGINT`/`SIGTERM`, no mesmo molde de `src/server.ts` | `src/server.ts` |

**Novas variáveis de ambiente** **(proposta)**, validadas em `src/config/env.ts`, que o worker também importa:

| Variável | Padrão |
| --- | --- |
| `WEBHOOK_POLL_INTERVAL_MS` | 2000 |
| `WEBHOOK_BATCH_SIZE` | 20 |
| `WEBHOOK_HTTP_TIMEOUT_MS` | 10000 |
| `WEBHOOK_MAX_PAYLOAD_BYTES` | 65536 |

## 9. Observabilidade

### 9.1 Logs (Pino existente, `src/shared/logger/index.ts`)

Todos os logs do módulo são estruturados e carregam `eventId`, `webhookId`, `orderId`, `customerId` e `attempt`, quando esses campos se aplicam ([09:29] Bruno).

| Evento de log | Nível | Campos principais |
| --- | --- | --- |
| `webhook_event_enqueued` | info | `orderId`, `fromStatus`, `toStatus`, `endpoints` (quantidade) |
| `webhook_delivery_succeeded` | info | `eventId`, `webhookId`, `httpStatus`, `durationMs`, `attempt` |
| `webhook_delivery_failed` | warn | `eventId`, `webhookId`, `httpStatus` ou `error`, `attempt`, `nextAttemptAt` |
| `webhook_moved_to_dead_letter` | error | `eventId`, `webhookId`, `reason` |
| `webhook_dead_letter_replayed` | info | `deadLetterId`, `eventId`, `userId` (auditoria, [09:36] Sofia) |
| `webhook_secret_rotated` | info | `webhookId`, `previousSecretExpiresAt` (nunca a secret) |
| `worker_started` e `worker_stopped` | info | `pollIntervalMs`, `batchSize` e `signal` |

**Redact (proposta derivada do código).** Incluir `*.secret` e `*.previousSecret` em `redactPaths` de `src/shared/logger/index.ts`, que hoje mascara só senha e token. A motivação é o histórico de secret vazada em log citado por Diego ([09:22] Diego). O corpo da resposta do cliente fica em `webhook_deliveries` e não vai para os logs.

### 9.2 Métricas

O projeto não tem biblioteca de métricas (`package.json`), e o pacote segue a linha de não acrescentar infraestrutura nem dependências (decisão derivada, ver §11). Na primeira fase, as métricas são **calculadas a partir das tabelas e dos logs**. **Todas as métricas desta seção são proposta.** Só o alvo de latência abaixo de 10 s vem da reunião. A exportação para Prometheus ou similar fica para depois.

| Métrica | Como medir | Alvo ou uso |
| --- | --- | --- |
| `webhook_delivery_latency_seconds` (p95, proposta de medição) | `deliveredAt - createdAt` dos eventos entregues na primeira tentativa | Abaixo de 10 s ([09:02] Marcos) |
| `webhook_outbox_pending_total` | `COUNT(*) WHERE status = 'PENDING' AND nextAttemptAt <= NOW()` | Detecta backlog ou worker parado |
| `webhook_outbox_oldest_pending_age_seconds` | `NOW() - MIN(createdAt)` dos pendentes vencidos | Alerta se passar de 10 s de forma sustentada |
| `webhook_delivery_attempts_total{result}` | Agregação de `webhook_deliveries.success` | Taxa de sucesso por endpoint |
| `webhook_dead_letter_total` | `COUNT(*)` em `webhook_dead_letter` sem `replayedAt` | Fila de trabalho do ADMIN |
| `webhook_rate_per_customer_per_minute` **(proposta)** | Contagem de `webhook_deliveries` por cliente por minuto | Só medição, sem limitar nada. É o dado que permite "observar" antes de decidir sobre rate limiting (RFC-Q-01, [09:39] Larissa) |

### 9.3 Tracing

Não existe stack de tracing distribuído no projeto, e adotar OpenTelemetry está fora do escopo (zero dependência nova). O rastreamento ponta a ponta é feito por **IDs de correlação**:

- **Do pedido ao evento.** O `orderId` liga o log `http_request` do `PATCH /orders/:id/status` (`src/middlewares/request-logger.middleware.ts`, que já emite `X-Request-Id`) ao `webhook_event_enqueued`.
- **Do evento ao cliente.** O `eventId` liga `webhook_event_enqueued`, cada tentativa em `webhook_deliveries` e os logs de entrega e DLQ. Ele também chega ao cliente no `X-Event-Id`, o que permite comparar com os logs dele durante o suporte.
- **Do cadastro à entrega.** O `webhookId`, enviado no `X-Webhook-Id`, identifica o cadastro envolvido ([09:44] Sofia).

## 10. Integração com o sistema existente

| Arquivo | Como o módulo de webhooks se integra |
| --- | --- |
| `src/modules/orders/order.service.ts` | Em `changeStatus`, depois de `tx.orderStatusHistory.create(...)` e ainda dentro de `this.prisma.$transaction`, chamar `await publishWebhookEvent(tx, order, from, to)`. O `order` já carregado traz `id`, `orderNumber`, `customerId` e `totalCents`. Um erro na inserção desfaz a mudança de status ([09:40] Bruno, [09:41] Bruno). O método `create` **não** muda (RFC-Q-11). |
| `src/modules/orders/order.status.ts` | Não muda. Só transições aprovadas por `canTransition` chegam a `publishWebhookEvent`. Por isso, `events` aceita qualquer valor do enum `OrderStatus`, mas `PENDING` só seria emitido na criação, que está fora do escopo. |
| `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts` | As classes `Webhook*Error` herdam de `AppError` ou das subclasses HTTP já existentes (`ConflictError`, `UnprocessableEntityError`), com códigos `WEBHOOK_*`. É o mesmo molde de `InvalidStatusTransitionError`, que estende `ConflictError`, e de `InsufficientStockError`, que estende `UnprocessableEntityError` ([09:28] Bruno). Nenhum arquivo de `src/shared/errors/` é alterado. |
| `src/shared/errors/index.ts` | Não muda. Os erros do módulo são exportados por `src/modules/webhooks/webhook.errors.ts` (novo). |
| `src/middlewares/error.middleware.ts` | Não muda. Já serializa `AppError` (`statusCode`, `errorCode`, `details`) ([09:29] Bruno). |
| `src/middlewares/auth.middleware.ts` | O router de webhooks usa `authenticate`, e o router admin usa `requireRole('ADMIN')`, como `src/modules/users/user.routes.ts` ([09:36] Larissa). |
| `src/middlewares/validate.middleware.ts` | Valida body, params e query com os schemas de `src/modules/webhooks/webhook.schemas.ts` (novo). |
| `src/shared/logger/index.ts` | O módulo usa o mesmo `logger`. Incluir `*.secret` e `*.previousSecret` em `redactPaths`. |
| `src/shared/http/response.ts` | `GET /customers/:customerId/webhooks` usa `paginated()`. |
| `src/routes/index.ts` | Incluir `webhooks` em `Controllers` e montar `router.use('/webhooks', ...)`, `router.use('/customers/:customerId/webhooks', ...)` (com `mergeParams`, registrado antes de `/customers`) e `router.use('/admin/webhooks', ...)`. |
| `src/app.ts` | Em `buildControllers`, instanciar `WebhookRepository`, `WebhookService` e `WebhookController`. |
| `src/server.ts` | Serve de modelo para `src/worker.ts` (novo): bootstrap, `logger.info('worker_started')` e encerramento com `SIGINT`/`SIGTERM` e `prisma.$disconnect()` ([09:11] Larissa). |
| `src/config/database.ts` | O worker importa o `prisma` exportado, criado por `createPrismaClient()` no próprio processo. É uma instância separada da API, com a mesma `DATABASE_URL` ([09:30] Bruno). |
| `src/config/env.ts` | Acrescentar ao `envSchema` as variáveis `WEBHOOK_*` da seção 8, com valores padrão. |
| `prisma/schema.prisma` | Novos models (seção 4) e relação `webhooks` em `Customer`, com uma nova migration em `prisma/migrations/`. |
| `package.json` | Novo script `"worker": "tsx watch --env-file=.env src/worker.ts"` (arquivo novo) para desenvolvimento e um equivalente `node --env-file=.env dist/worker.js` para produção, no mesmo molde de `dev` e `start` ([09:11] Larissa). |
| `tests/setup.ts` | Incluir `deleteMany` das tabelas `webhook_*` antes de `order` e `customer` no `beforeEach`, por causa das FKs. |
| `tests/helpers/factories.ts` | Reusar `bootstrapAuthenticatedUser('ADMIN' \| 'OPERATOR')`, `createTestCustomer` e `createTestProduct` nos testes do módulo. |

**Estrutura do módulo** ([09:27] Bruno, [09:28] Bruno):

```
src/modules/webhooks/          # (novo) módulo inteiro
├── webhook.controller.ts      # (novo)
├── webhook.service.ts         # (novo)
├── webhook.repository.ts      # (novo)
├── webhook.routes.ts          # (novo) /webhooks, /customers/:customerId/webhooks e /admin/webhooks
├── webhook.schemas.ts         # (novo) Zod (https, events)
├── webhook.errors.ts          # classes WEBHOOK_*        (proposta: arquivo)
├── webhook.publisher.ts       # publishWebhookEvent(tx…) (proposta: arquivo)
├── webhook.signer.ts          # HMAC-SHA256              (proposta: arquivo)
└── webhook.worker.ts          # (novo) loop de polling e envio ([09:28] Bruno)
src/worker.ts                  # (novo) entry-point do processo worker ([09:11] Larissa)
```

## 11. Dependências e compatibilidade

**Runtime: nenhuma dependência nova.** É uma decisão derivada do reuso dos padrões ([09:30] Larissa) e da recusa a infraestrutura nova ([09:07] Diego).

| Necessidade | O que já existe |
| --- | --- |
| HMAC e geração de secret | `node:crypto` (`createHmac`, `randomBytes`) |
| Chamada HTTP com timeout | `fetch` e `AbortSignal.timeout`, nativos do Node 20 (`"engines": { "node": ">=20" }` no `package.json`) |
| UUID | `uuid` 11.0.3, já no `package.json`, ou `crypto.randomUUID` |

**Banco.**
- MySQL 8.0 (`docker-compose.yml`) com Prisma 5.22.
- A migration só acrescenta tabelas e uma relação, sem alterar colunas existentes.
- `createMany` é suportado pelo Prisma no MySQL.

**Compatibilidade da API.**
- Os endpoints de webhooks são novos.
- O contrato de `PATCH /api/v1/orders/:id/status` não muda.
- A latência desse endpoint cresce por uma consulta e um insert a mais na transação.

**Processo de deploy.** Entra um novo processo, `npm run worker`, que usa o mesmo arquivo `.env` da API (criado a partir de `.env.example`, com a mesma `DATABASE_URL`).

**Revisão de segurança.** Sofia precisa de 2 dias úteis para revisar o HMAC e a geração de secret antes do deploy ([09:46] Sofia).

## 12. Critérios de aceite técnicos

| ID | Critério |
| --- | --- |
| FDD-CA-01 | Um teste de integração mostra que um erro forçado em `publishWebhookEvent` desfaz `changeStatus`: o status, `order_status_history` e o estoque ficam inalterados. |
| FDD-CA-02 | Uma mudança de status para um status assinado cria exatamente uma linha na outbox por endpoint ativo assinante. Para status não assinado, não cria nenhuma. |
| FDD-CA-03 | O payload gravado tem os campos da seção 5.1, sem itens, e não muda se o pedido for alterado depois. |
| FDD-CA-04 | Com um endpoint de teste que responde 2xx, o worker marca `DELIVERED` em até 10 s depois do commit, com polling de 2 s. |
| FDD-CA-05 | A requisição de saída leva os 5 headers da seção 6.8, e `X-Signature` confere com HMAC-SHA256 do corpo bruto com a secret do endpoint. |
| FDD-CA-06 | Com timeout acima de 10 s ou resposta 5xx, os agendamentos seguem 1m, 5m, 30m, 2h e 12h (testado com relógio controlado). Depois da última falha, o evento fica `FAILED` e entra em `webhook_dead_letter`. |
| FDD-CA-07 | O replay como OPERATOR retorna 403. Como ADMIN, retorna 202, devolve o evento a `PENDING` com o mesmo `event_id` e registra `webhook_dead_letter_replayed` com o `userId`. |
| FDD-CA-08 | Criar ou editar com URL `http://` retorna 400 com o detalhe `WEBHOOK_INVALID_URL`. |
| FDD-CA-09 | Um payload acima de 64 KB não é enviado e vai para a DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE`. |
| FDD-CA-10 | Depois da rotação, as duas secrets validam até `previousSecretExpiresAt`, e depois só a nova (sujeito a RFC-Q-08). |
| FDD-CA-11 | `GET /webhooks/:id/deliveries` retorna no máximo 100 registros, do mais recente para o mais antigo. |
| FDD-CA-12 | Nenhuma secret aparece em logs nem em respostas de listagem ou edição. |
| FDD-CA-13 | Todos os códigos de erro próprios do módulo (classes `Webhook*Error` e motivos de DLQ) começam com `WEBHOOK_`. As validações Zod continuam saindo como `VALIDATION_ERROR`, com o código `WEBHOOK_*` no detalhe (§7). `src/middlewares/error.middleware.ts` não foi alterado. |

## 13. Riscos e mitigação

| Risco técnico | Mitigação |
| --- | --- |
| O worker cai entre o envio e a marcação, e o evento é reenviado | Aceito pela garantia at-least-once. O cliente deduplica pelo `X-Event-Id` ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)) |
| Um evento fica preso em `PROCESSING` depois de um crash | Recuperação por `lockedAt` (seção 5.2, RFC-Q-12) |
| A transação de `changeStatus` fica mais lenta | Uma consulta indexada (`customerId, active`) e um `createMany` só quando há assinantes ([09:34] Bruno) |
| Carga de polling no MySQL | Índice `(status, nextAttemptAt)`, lote pequeno e intervalo de 2 s |
| A outbox cresce sem limite | Índices. O arquivamento fica para fase futura (RFC-Q-04, [09:08] Diego) |
| Secret em logs ou respostas | `redactPaths` (proposta derivada de `src/shared/logger/index.ts`), a secret omitida nas respostas e revisão de segurança ([09:46] Sofia) |
| Eventos de um mesmo pedido fora de ordem durante as retentativas | Limitação documentada (RFC-Q-07) |
| Avalanche de chamadas para um cliente | Métrica por cliente e decisão posterior (RFC-Q-01) |
