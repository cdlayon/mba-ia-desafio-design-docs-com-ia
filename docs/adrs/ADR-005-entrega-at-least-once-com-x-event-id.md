# ADR-005: Entrega at-least-once com deduplicação pelo cliente via `X-Event-Id`

## Status

Aceito

## Metadados

| Campo | Valor |
| --- | --- |
| Data | Reunião técnica de quinta-feira, 09:00–09:53 |
| Participantes da decisão | Diego (Plataforma), Larissa (Tech Lead), Sofia (Segurança), Marcos (PM) |
| Relacionados | [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md), [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md) |

## Contexto

- O fluxo outbox, worker e retry ([ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)) pode reenviar um evento que o cliente já recebeu. Dois casos comuns:
  - o cliente processou o evento, mas respondeu depois do timeout de 10 segundos;
  - o worker caiu depois do envio e antes de gravar o resultado.
- A equipe precisava escolher entre aceitar duplicatas ou garantir entrega exatamente uma vez ([09:24] Diego).

## Decisão

1. **Garantia at-least-once.** O cliente pode receber o mesmo evento mais de uma vez e precisa estar preparado ([09:24] Diego, [09:26] Larissa).
2. **Identificador do evento.** Cada evento recebe um `event_id` UUID, gerado quando entra na outbox e enviado no header **`X-Event-Id`**. O `event_id` também vai no corpo do payload ([09:25] Diego, [09:43] Diego, [09:44] Diego).
3. **Deduplicação no cliente.** O cliente descarta duplicatas pelo `event_id` ([09:25] Diego).
4. **Estabilidade entre retentativas.** O `event_id` não muda entre retentativas nem em replays da DLQ. Por isso ele é gerado na inserção na outbox, e não em cada envio ([09:25] Diego).
5. **Comunicação.** Marcos documenta a garantia em destaque no portal de desenvolvedor ([09:26] Marcos).

## Alternativas Consideradas

| Alternativa | Por que foi descartada |
| --- | --- |
| Exactly-once | Exigiria coordenação dos dois lados e é muito mais complexo. At-least-once com `event_id` resolve "99% dos casos" ([09:25] Diego). |

## Consequências

**Positivas**
- O modelo é simples e segue o padrão de mercado, como Stripe e GitHub ([09:25] Diego).
- O retry e o replay manual da DLQ podem reenviar sem risco de criar um evento "novo" para o cliente.

**Negativas**
- A responsabilidade pela deduplicação fica com o cliente ([09:25] Sofia). Um cliente que não deduplicar pode processar a mesma mudança de status duas vezes.
- A plataforma não sabe se o cliente processou um evento entregue em duplicidade.

**Trade-off explícito:** a equipe aceita duplicatas, tratadas pelo cliente, em troca de não perder eventos e de não precisar coordenar os dois lados.
