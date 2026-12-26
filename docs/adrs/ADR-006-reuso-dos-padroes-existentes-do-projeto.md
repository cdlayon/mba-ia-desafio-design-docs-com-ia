# ADR-006: Reuso dos padrões existentes do projeto no módulo de webhooks

## Status

Aceito

## Metadados

| Campo | Valor |
| --- | --- |
| Data | Reunião técnica de quinta-feira, 09:00–09:53 |
| Participantes da decisão | Bruno (Pedidos), Larissa (Tech Lead), Diego (Plataforma), Sofia (Segurança, no controle de acesso) |
| Relacionados | [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md) |

## Contexto

O código atual já tem padrões consolidados, levantados na reunião ([09:27]–[09:30] Bruno) e confirmados no repositório:

| Padrão | Onde está no código |
| --- | --- |
| Um módulo por domínio, com `controller`, `service`, `repository`, `routes` e `schemas` | `src/modules/orders/`, `src/modules/customers/`, `src/modules/products/` |
| Erros de domínio herdam de `AppError` (`statusCode`, `errorCode`, `details`) | `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts` (`InvalidStatusTransitionError`, `InsufficientStockError`) |
| Códigos de erro em `UPPER_SNAKE_CASE` (`INSUFFICIENT_STOCK`, `INVALID_STATUS_TRANSITION`) | `src/shared/errors/http-errors.ts` |
| Middleware de erro centralizado que trata `AppError`, `ZodError` e erros do Prisma (`P2002`, `P2025`) | `src/middlewares/error.middleware.ts` |
| Logger Pino com `redact` de campos sensíveis | `src/shared/logger/index.ts` |
| Validação com Zod pelo middleware `validate` | `src/middlewares/validate.middleware.ts`, `*.schemas.ts` |
| Autenticação JWT e controle de role com `authenticate` e `requireRole` | `src/middlewares/auth.middleware.ts`, usados em `src/modules/users/user.routes.ts` |
| Montagem dos módulos: controllers em `buildControllers` e rotas em `buildApiRouter` | `src/app.ts`, `src/routes/index.ts` |
| Resposta paginada com `paginated()` | `src/shared/http/response.ts` |
| IDs UUID (`@db.Char(36)`) | `prisma/schema.prisma` |

## Decisão

Reusar ao máximo o que já existe. O webhook vira um módulo igual aos outros ([09:30] Larissa):

1. **Módulo `src/modules/webhooks/` (novo).** Tem a estrutura completa de controller, service, repository, routes e schemas ([09:27] Bruno). A lógica do worker fica em `src/modules/webhooks/webhook.worker.ts` (novo). Bruno sugeriu esse nome ou `webhook.processor.ts` ([09:28] Bruno), e este pacote adota `webhook.worker.ts`.
2. **Erros e códigos.** As classes de erro do módulo herdam de `AppError`, e os códigos usam o prefixo **`WEBHOOK_`**, por exemplo `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` e `WEBHOOK_SECRET_REQUIRED` ([09:28] Bruno, [09:29] Larissa).
3. **Logs e tratamento de erro.** O módulo usa o Pino existente. O `errorMiddleware` não muda, porque já trata os novos erros que herdam de `AppError` ([09:29] Bruno).
4. **Controle de acesso.** O replay da DLQ usa `requireRole('ADMIN')`. O CRUD de configuração usa só `authenticate`, aberto a qualquer role autenticada ([09:36] Larissa, [09:37] Sofia).
5. **Integração com pedidos.** A integração com `OrderService` é feita por uma função **`publishWebhookEvent(tx, order, fromStatus, toStatus)`**, que recebe o `tx` da transação corrente, sem injetar o repository inteiro ([09:41] Bruno, [09:41] Diego).
6. **Identificadores.** Os IDs são UUID, como em todo o projeto ([09:51] Larissa).
7. **Prisma no worker.** O worker cria a própria instância de `PrismaClient`, com a mesma `DATABASE_URL` ([09:30] Bruno).

## Alternativas Consideradas

| Alternativa | Por que foi descartada |
| --- | --- |
| Injetar um `WebhookRepository` inteiro no construtor de `OrderService` | Basta uma função recebendo o `tx`. Não é preciso acoplar o serviço de pedidos ao repositório de webhooks ([09:41] Bruno, [09:41] Diego). |
| Adotar outra solução de logging no módulo | O Pino já está no projeto inteiro. Bruno: "Não vamos botar nada novo" ([09:29] Bruno). |
| Usar uma fila externa (Redis) em vez dos recursos existentes | É mais infraestrutura do que um time pequeno precisa, e está descartada no [ADR-001](ADR-001-outbox-no-mysql.md) ([09:07] Larissa, [09:07] Diego). |

## Consequências

**Positivas**
- O time conhece o padrão e a curva de aprendizado é baixa.
- Os erros do módulo saem no formato `{ error: { code, message, details } }` sem nenhuma mudança em `src/middlewares/error.middleware.ts`.

**Negativas e pontos de atenção encontrados no código**
- **`NotFoundError` fixa o código.** Em `src/shared/errors/http-errors.ts`, o código `'NOT_FOUND'` é fixo. Para devolver `WEBHOOK_NOT_FOUND` sem alterar o código compartilhado, o módulo precisa de uma classe própria que herde de `AppError`.
- **Zod vira `VALIDATION_ERROR`.** `src/middlewares/validate.middleware.ts` converte qualquer `ZodError` em `ValidationError` com código `VALIDATION_ERROR`. Uma regra `https` no schema Zod ([09:23] Sofia) chega ao cliente como `VALIDATION_ERROR`, e não como `WEBHOOK_INVALID_URL`. O FDD detalha como os dois convivem.
- **Sem métricas nem tracing.** O projeto herda essa ausência, porque o `package.json` não tem essas dependências. A observabilidade inicial se apoia em logs Pino e em consultas às tabelas (ver FDD).

**Trade-off explícito:** a equipe aceita as limitações dos padrões atuais em troca de consistência com a base de código e zero dependência nova.
