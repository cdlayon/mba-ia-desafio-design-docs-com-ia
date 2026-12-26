# ADR-002: Worker em processo separado, com polling de 2 segundos

## Status

Aceito

## Metadados

| Campo | Valor |
| --- | --- |
| Data | Reunião técnica de quinta-feira, 09:00–09:53 |
| Participantes da decisão | Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (PM, validou a latência) |
| Relacionados | [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-006](ADR-006-reuso-dos-padroes-existentes-do-projeto.md) |

## Contexto

- Com a outbox decidida ([ADR-001](ADR-001-outbox-no-mysql.md)), falta definir como os eventos serão lidos e enviados.
- O requisito de produto é entregar em menos de 10 segundos ([09:02] Marcos).
- O MySQL não tem listener nativo como o `NOTIFY/LISTEN` do Postgres. Uma trigger só executa SQL e não avisa processo externo ([09:09] Diego).
- O único processo Node do projeto hoje é a API, iniciada por `src/server.ts` (scripts `dev` e `start` do `package.json`). Ele cria o servidor HTTP e trata `SIGINT`/`SIGTERM` com `prisma.$disconnect()`.

## Decisão

1. **Polling em loop a cada 2 segundos.** O worker busca os eventos pendentes mais antigos (ordem de `created_at`) em lote pequeno, processa e marca o resultado ([09:08] Diego, [09:09] Diego). No pior caso, a latência é de cerca de 2 segundos, e isso foi aceito ([09:10] Marcos, [09:10] Larissa).
2. **Processo separado da API.** O worker não roda na mesma instância da API, para não morrer quando a API reinicia ([09:11] Diego).
3. **Novo entry-point.** O worker ganha o arquivo `src/worker.ts` (novo), no mesmo molde de `src/server.ts`, e o script `npm run worker` ([09:11] Larissa). A lógica de processamento fica dentro do módulo, em `src/modules/webhooks/webhook.worker.ts` (novo) ([09:28] Bruno).
4. **Mesmo banco, PrismaClient próprio.** O worker usa a mesma stack e a mesma `DATABASE_URL`, mas tem a sua própria instância de `PrismaClient`, porque o PrismaClient é por processo ([09:11] Diego, [09:30] Bruno). No código, basta importar o `prisma` exportado por `src/config/database.ts`. Ele é criado por `createPrismaClient()` ao carregar o módulo e, portanto, já é próprio do processo do worker.
5. **Um único worker.** A ordem de entrega vale por `order_id` e só enquanto houver um único worker. Não há garantia de ordem global ([09:12] Diego, [09:13] Larissa). Os clientes não pediram ordem global ([09:14] Marcos).

## Alternativas Consideradas

| Alternativa | Por que foi descartada |
| --- | --- |
| Trigger no MySQL para tornar o worker reativo | A trigger só executa SQL. Avisar o worker exigiria improvisos, como escrever em arquivo ou chamar um endpoint. O polling de 2 segundos já atende o requisito de menos de 10 segundos ([09:09] Bruno, [09:09] Diego). |
| Worker dentro do processo da API | Se a API reiniciar, o worker cai junto ([09:11] Diego). |
| Vários workers em paralelo | Perde a garantia de ordem por pedido. Particionar por `order_id` ou usar lock pessimista fica para o futuro ([09:12] Diego, [09:13] Diego). |

## Consequências

**Positivas**
- O worker fica isolado da API: um deploy ou restart de um não interrompe o outro.
- O projeto continua com a mesma stack, sem infraestrutura nova.
- A latência prevista (cerca de 2 segundos) fica bem abaixo da meta de 10 segundos.
- Com um único worker, as entregas de um mesmo pedido seguem a ordem de criação na outbox.

**Negativas**
- Há mais um processo para implantar, monitorar e reiniciar.
- O polling gera consultas ao banco a cada 2 segundos, mesmo sem eventos.
- Um único worker limita a vazão e é ponto único de falha: se ele parar, as entregas param e a outbox acumula.
- Escalar horizontalmente exige uma nova decisão (particionamento ou lock), registrada como questão em aberto no RFC.

**Trade-off explícito:** a equipe aceita latência de cerca de 2 segundos, carga constante de polling e um único worker em troca de simplicidade e ordem por pedido sem coordenação entre processos.
