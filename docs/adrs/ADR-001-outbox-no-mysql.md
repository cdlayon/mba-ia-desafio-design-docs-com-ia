# ADR-001: Padrão Outbox no MySQL existente

## Status

Aceito

## Metadados

| Campo | Valor |
| --- | --- |
| Data | Reunião técnica de quinta-feira, 09:00–09:53 |
| Participantes da decisão | Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos) |
| Relacionados | [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-007](ADR-007-snapshot-do-payload-e-filtro-na-insercao.md) |

## Contexto

- Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) fazem polling em `GET /orders` para descobrir mudanças de status e pediram notificação ativa. Para eles, "tempo real" é qualquer coisa abaixo de 10 segundos ([09:00] Marcos, [09:02] Marcos).
- A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`). Ela roda dentro de `this.prisma.$transaction(async (tx) => ...)` e, na mesma transação:
  1. lê o pedido com os itens;
  2. valida a transição com `canTransition` (`src/modules/orders/order.status.ts`);
  3. debita ou repõe estoque (`shouldDebitStock` / `shouldReplenishStock`);
  4. atualiza `orders` e insere em `order_status_history`.
- Bruno descreveu essa transação como "já pesada" ([09:04] Bruno).
- Uma chamada HTTP dentro dela travaria a mudança de status de outros pedidos sempre que um cliente estivesse lento ([09:04] Bruno). Com o cliente fora do ar, também não faz sentido dar rollback na mudança de status ([09:04] Bruno).
- A aplicação não tem filas, eventos nem notificações externas. O banco é MySQL via Prisma (`prisma/schema.prisma`, `provider = "mysql"`) e o time é pequeno ([09:07] Diego).

## Decisão

Adotar o **padrão Outbox na própria base MySQL** ([09:06] Diego, [09:08] Larissa):

1. **Insert na mesma transação.** Dentro da transação de `changeStatus`, usando o mesmo `tx` (`Prisma.TransactionClient`), o sistema insere o evento na nova tabela `webhook_outbox`, junto com o update de `orders` e o insert em `order_status_history` ([09:06] Diego, [09:40] Bruno).
2. **Falha derruba tudo.** Se a inserção na outbox falhar, a transação inteira sofre rollback. Não pode existir mudança de status sem o evento correspondente ([09:40] Bruno, [09:41] Diego).
3. **Envio fora da transação.** Um worker separado lê a outbox e faz as chamadas HTTP. A forma de leitura está no [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md).
4. **Índices.** A tabela tem índice em `status` (pendente, processando, falhou, entregue) e em `created_at`. O worker lê só os pendentes, em lotes pequenos ([09:08] Diego).
5. **Identificadores.** As chaves primárias são UUID, como no resto do projeto ([09:51] Larissa). Em `prisma/schema.prisma`, todos os models de entidade usam `@id @default(uuid()) @db.Char(36)`. A única exceção é `OrderNumberSequence`, uma tabela técnica de sequência com `id Int`.
6. **Arquivamento.** Arquivar as linhas entregues (cerca de 30 dias) fica **fora do escopo** desta feature ([09:08] Diego).

## Alternativas Consideradas

| Alternativa | Por que foi descartada |
| --- | --- |
| Disparo HTTP síncrono dentro de `OrderService.changeStatus` | Um cliente lento travaria a mudança de status de outros pedidos. Com o cliente fora do ar, restaria escolher entre perder o evento e desfazer uma mudança de status válida ([09:04] Bruno, [09:06] Diego: "Síncrono está fora de questão"). |
| Redis Streams ou outra fila externa | Exige subir e operar infraestrutura nova. Para um time pequeno, Redis Cluster foi considerado overengineering ([09:07] Larissa, [09:07] Diego). |

## Consequências

**Positivas**
- O evento e a mudança de status são atômicos: se a transação comitou, o evento existe, e se houve rollback, ele some junto ([09:06] Diego).
- Não há infraestrutura nova. O projeto continua com MySQL, Prisma e as mesmas migrations.
- Um cliente indisponível não afeta a API de pedidos.

**Negativas**
- A tabela `webhook_outbox` cresce sem parar até existir um processo de arquivamento, que está fora de escopo ([09:08] Diego). Os índices em `status` e `created_at` reduzem o custo de leitura, mas não o de armazenamento.
- A latência de entrega passa a depender do intervalo de polling do worker ([ADR-002](ADR-002-worker-em-processo-separado-com-polling.md)).
- A transação de `changeStatus` ganha um insert por webhook assinante, que é mais uma escrita na transação já descrita como pesada.

**Trade-off explícito:** a equipe aceita latência de segundos e o crescimento da tabela em troca de consistência garantida entre status e evento, sem nova infraestrutura.
