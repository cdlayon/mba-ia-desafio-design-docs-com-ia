# ADR-007: Payload enxuto renderizado na inserção (snapshot) e filtro de eventos na inserção

## Status

Aceito

## Metadados

| Campo | Valor |
| --- | --- |
| Data | Reunião técnica de quinta-feira, 09:00–09:53 |
| Participantes da decisão | Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (PM), Sofia (Segurança, no limite de tamanho) |
| Relacionados | [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) |

Esta ADR registra decisões secundárias que mudam o desenho da tabela `webhook_outbox` e da transação de `changeStatus`, por isso não ficaram só no FDD.

## Contexto

- **Formato do payload.** Era preciso definir os campos, e se os itens do pedido entrariam ([09:43] Marcos).
- **Momento do filtro.** Cada webhook escolhe os status que quer ouvir, por exemplo "só SHIPPED e DELIVERED". Faltava decidir se o filtro seria aplicado na inserção na outbox ou no envio ([09:33] Marcos, [09:34] Diego).
- **O que a outbox guarda.** Ela poderia guardar o payload já pronto ou só o `order_id`, montando o payload no envio ([09:51] Bruno).
- **Limite de tamanho.** Sofia pediu um limite e preferiu dar erro a truncar ([09:23] Sofia).

## Decisão

1. **Payload enxuto em JSON** ([09:43] Diego, [09:44] Bruno), com:
   - `event_id`;
   - `event_type` = `"order.status_changed"`;
   - `timestamp` em ISO 8601;
   - `order_id`, `order_number`, `from_status`, `to_status` e `customer_id`;
   - os campos básicos do pedido, como `total_cents`.

   Os **itens do pedido não vão**. Quem quiser detalhes consulta `GET /orders/:id` ([09:43] Diego).
2. **Snapshot na inserção.** O payload é montado no momento da inserção na outbox, dentro da transação de `changeStatus`. Assim, o evento reflete o pedido no momento da mudança de status, mesmo que o pedido mude depois ([09:52] Larissa, [09:52] Diego, [09:52] Bruno).
3. **Filtro na inserção.** Só são inseridos eventos para webhooks do cliente que assinam o `to_status`. Se nenhum webhook do cliente quer aquele status, nada é inserido ([09:33] Marcos, [09:34] Bruno, [09:34] Diego).
4. **Limite de 64KB.** Se o payload passar desse tamanho, o evento **não é enviado** e o caso é tratado como erro. O payload nunca é truncado ([09:23] Sofia, [09:24] Diego, [09:24] Larissa). O FDD detalha onde a verificação acontece.

## Alternativas Consideradas

| Alternativa | Por que foi descartada |
| --- | --- |
| Guardar só o `order_id` e montar o payload no envio | Se o pedido mudasse entre a inserção e o envio, o evento descreveria um estado diferente do que gerou a mudança. Larissa chamou isso de "caso esquisito" ([09:52] Larissa). |
| Filtrar os status no momento do envio | Criaria linhas inúteis na outbox. Filtrar na inserção economiza espaço ([09:34] Bruno, [09:34] Diego). |
| Incluir os itens do pedido no payload | Infla o evento sem necessidade ([09:43] Diego). |
| Truncar payloads acima do limite | Um payload desse tamanho indica que algo está errado, e um evento truncado seria inválido para o cliente ([09:23] Sofia). |

## Consequências

**Positivas**
- O evento é fiel ao momento da mudança, o que combina com o replay manual da DLQ ([ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)): o replay reenvia o mesmo snapshot.
- O worker não precisa consultar `orders` para enviar e só lê a outbox.
- O payload pequeno reduz o tráfego e o tamanho da tabela.

**Negativas**
- **Assinaturas não retroagem.** Uma mudança na assinatura do webhook (status ou URL) não afeta eventos já na outbox, porque o snapshot e o filtro já foram aplicados. O worker continua lendo a URL e a secret atuais do cadastro no momento do envio.
- **Mais escrita na transação.** O payload é gravado uma vez por webhook assinante, o que aumenta o volume escrito em `changeStatus`.
- **Dependência do portal.** O cliente que quiser os itens precisa fazer uma segunda chamada (`GET /orders/:id`, [09:43] Diego). Isso precisa constar no portal que Marcos vai manter ([09:40] Marcos).

**Trade-off explícito:** a equipe aceita mais escrita na transação e eventos imutáveis em troca de fidelidade ao momento da mudança e de um worker mais simples.
