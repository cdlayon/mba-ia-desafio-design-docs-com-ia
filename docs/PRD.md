# PRD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| Produto | Order Management System (OMS) |
| Feature | Webhooks de notificação de mudança de status de pedido |
| PM responsável | Marcos |
| Tech Lead | Larissa |
| Status | Aprovado em reunião, aguardando revisão de design |
| Prazo-alvo | Fim de novembro, pedido da Atlas Comercial ([09:45] Marcos) |
| Documentos técnicos | [RFC](RFC.md), [FDD](FDD.md), [ADRs](adrs/), [Tracker](TRACKER.md) |

## 1. Resumo e contexto da feature

Hoje, os clientes B2B do OMS só descobrem que o status de um pedido mudou consultando a API repetidas vezes. Esta feature permite que cada cliente **cadastre endpoints HTTPS** e **receba automaticamente uma notificação assinada** sempre que um pedido dele mudar para um dos status que ele escolheu. A notificação chega em segundos, tem retentativas automáticas e conta com histórico de entregas consultável.

O pedido veio formalmente de três clientes: **Atlas Comercial, MaxDistribuição e Nova Cargo** ([09:00] Marcos).

## 2. Problema e motivação

- **PRD-PROB-01. Polling lento e caro.** Os clientes chamam `GET /orders` periodicamente para saber se algo mudou. Isso deixa a integração lenta e cara para eles ([09:00] Marcos).
- **PRD-PROB-02. Risco comercial.** A Atlas Comercial indicou que pode migrar para um concorrente se a solução não sair até o fim do trimestre ([09:00] Marcos).
- **PRD-PROB-03. O sistema não notifica ninguém.** O OMS não tem notificação externa, eventos nem filas. Uma mudança de status só fica registrada no banco, no pedido e no histórico de status (`orders` e `order_status_history` em `prisma/schema.prisma`).

## 3. Público-alvo e cenários de uso

| Público | Necessidade |
| --- | --- |
| Equipes de integração dos clientes B2B (Atlas, MaxDistribuição, Nova Cargo) | Receber as mudanças de status sem polling e validar que a notificação é autêntica |
| Usuários autenticados do OMS que representam o cliente | Cadastrar e manter os webhooks pela API, com JWT do sistema ([09:32] Marcos) |
| Administradores (role `ADMIN`) | Reprocessar entregas que falharam de forma definitiva ([09:36] Sofia) |
| PM e portal de desenvolvedor | Documentar a integração ([09:40] Marcos): deduplicação ([09:26] Marcos) e consulta de detalhes por `GET /orders/:id` ([09:43] Diego) |

**Cenários**
1. **PRD-CEN-01. Cadastro.** A Nova Cargo cadastra `https://.../oms` assinando `SHIPPED` e `DELIVERED` e guarda a secret devolvida na criação ([09:31] Marcos, [09:33] Marcos).
2. **PRD-CEN-02. Notificação.** Um operador muda o pedido para `SHIPPED`. Em cerca de 2 s, o endpoint da Nova Cargo recebe o evento assinado ([09:10] Larissa).
3. **PRD-CEN-03. Indisponibilidade.** O endpoint da MaxDistribuição fica 2 h fora do ar em manutenção. As retentativas entregam o evento quando ele volta, sem ação manual ([09:16] Diego).
4. **PRD-CEN-04. Diagnóstico.** A Atlas consulta as últimas 100 entregas para investigar uma falha ([09:34] Marcos).
5. **PRD-CEN-05. Reprocessamento.** Um ADMIN reprocessa um evento que esgotou as retentativas, e o replay fica registrado ([09:18] Diego, [09:36] Sofia).
6. **PRD-CEN-06. Rotação.** A Atlas suspeita de vazamento da secret e pede uma nova. A antiga vale por mais 24 h, enquanto ela migra ([09:21] Sofia, [09:22] Diego).

## 4. Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta |
| --- | --- | --- | --- |
| PRD-OBJ-01 | Notificar mudanças de status "em tempo real" | Tempo entre a mudança de status e a primeira tentativa de entrega | **Abaixo de 10 s** ([09:02] Marcos), com cerca de 2 s esperados pelo polling ([09:10] Larissa). Propomos acompanhar pelo p95 |
| PRD-OBJ-02 | Atender os clientes que pediram a feature | Clientes solicitantes com pelo menos um webhook ativo recebendo eventos (métrica derivada) | **3 de 3** (Atlas, MaxDistribuição e Nova Cargo, [09:00] Marcos) até o fim de novembro ([09:45] Marcos) |
| PRD-OBJ-03 | Não perder notificações | Mudanças de status assinadas sem evento correspondente na outbox | **0** ([09:40] Bruno, [09:41] Diego) |
| PRD-OBJ-04 | Absorver indisponibilidades temporárias do cliente | Janela de retentativa antes da DLQ | **Cerca de 15 h** (1m/5m/30m/2h/12h) ([09:17] Diego) |
| PRD-OBJ-05 | Reduzir o polling em `GET /orders` dos três clientes | Volume de chamadas a `GET /orders` por cliente, antes e depois | Métrica de acompanhamento, sem meta numérica, porque a reunião não fixou uma. A linha de base deve ser medida antes do lançamento ([09:00] Marcos) |

## 5. Escopo

### 5.1 Incluso

- O CRUD de configuração de webhooks por cliente, com filtro de status ([09:31]–[09:33] Marcos e Bruno).
- A notificação de toda mudança de status feita por `changeStatus` ([09:40] Bruno).
- A assinatura HMAC-SHA256 com secret por endpoint e a rotação com grace period de 24 h ([09:22] Sofia).
- Retentativas automáticas e DLQ com replay manual por ADMIN ([09:17] Larissa, [09:18] Diego).
- O histórico de entregas por webhook ([09:34] Marcos).

### 5.2 Fora de escopo

| ID | Item | Situação na reunião | Origem |
| --- | --- | --- | --- |
| PRD-OUT-01 | Aviso por e-mail ao cliente quando o webhook falha repetidamente | **Descartado nesta fase.** Talvez entre na próxima, depois de medir o impacto | [09:37] Marcos, [09:37] Larissa, [09:38] Marcos |
| PRD-OUT-02 | Dashboard ou painel visual para o cliente | **Descartado.** Só endpoints. O painel é projeto separado do time de frontend | [09:39] Marcos, [09:40] Larissa |
| PRD-OUT-03 | Rate limiting de envio por cliente | **Adiado.** A equipe vai observar e decidir depois | [09:38] Diego, [09:39] Larissa |
| PRD-OUT-04 | Webhooks de entrada (cliente → plataforma) | **Descartado.** Só saída | [09:02] Marcos, [09:03] Sofia |
| PRD-OUT-05 | Ordem global de eventos e vários workers em paralelo | **Adiado** ("problema do futuro") | [09:13] Diego, [09:13] Larissa, [09:14] Marcos |
| PRD-OUT-06 | Arquivamento das linhas entregues da outbox | **Fora do escopo** da feature | [09:08] Diego |
| PRD-OUT-07 | Entrega exactly-once | **Descartada** em favor de at-least-once | [09:25] Diego |
| PRD-OUT-08 | Itens do pedido no payload | **Descartado.** O cliente consulta `GET /orders/:id` | [09:43] Diego |

## 6. Requisitos funcionais

| ID | Requisito | Origem |
| --- | --- | --- |
| PRD-FR-01 | Um usuário autenticado cadastra um webhook informando o cliente, a URL e a lista de status de interesse (`POST`). | [09:31] Marcos, [09:32] Larissa |
| PRD-FR-02 | A secret do webhook é **gerada pela plataforma** e devolvida na criação. | [09:31] Marcos |
| PRD-FR-03 | O `customer_id` é informado na requisição (body ou path) e **não** é extraído do JWT. | [09:32] Larissa, [09:33] Bruno |
| PRD-FR-04 | Um usuário autenticado lista os webhooks de um cliente (`GET`). | [09:33] Bruno |
| PRD-FR-05 | Um usuário autenticado edita um webhook (`PATCH`) e o remove (`DELETE`). | [09:33] Bruno |
| PRD-FR-06 | Cada webhook escolhe os status que quer receber. Só esses geram notificação. | [09:33] Marcos, [09:34] Bruno |
| PRD-FR-07 | Toda mudança de status de pedido gera uma notificação `order.status_changed` para cada webhook ativo do cliente que assina o novo status. | [09:40] Bruno, [09:43] Diego |
| PRD-FR-08 | Toda notificação é assinada com HMAC-SHA256 no header `X-Signature`. | [09:20] Sofia, [09:22] Sofia |
| PRD-FR-09 | O cliente pode solicitar uma nova secret pela API. A anterior continua válida por 24 h. | [09:21] Sofia |
| PRD-FR-10 | Notificações que falham são retentadas automaticamente, com intervalos de 1m, 5m, 30m, 2h e 12h (cerca de 15 h no total). A contagem exata de envios está no [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) e na RFC-Q-09. | [09:17] Diego, [09:17] Larissa, [09:48] Larissa |
| PRD-FR-11 | Notificações que esgotam as retentativas vão para uma DLQ, com a payload, o motivo e a data. | [09:18] Diego |
| PRD-FR-12 | Um ADMIN reprocessa um item da DLQ (`POST /admin/webhooks/dead-letter/:id/replay`), e o replay registra quem o executou. | [09:18] Diego, [09:36] Sofia |
| PRD-FR-13 | O cliente consulta o histórico das últimas 100 entregas de um webhook, com resultado, payload, resposta e tempo de resposta (`GET /webhooks/:id/deliveries`). | [09:34] Marcos |
| PRD-FR-14 | Cada notificação identifica o evento (para deduplicação), a assinatura, o instante do envio e o cadastro de origem. Os headers estão no [FDD](FDD.md) §6.8. | [09:44] Diego, [09:44] Sofia, [09:45] Diego |
| PRD-FR-15 | A notificação traz os dados básicos do pedido e da mudança (identificadores, status anterior e novo, valor total e data), sem os itens. Os campos estão no [FDD](FDD.md) §5.1. | [09:43] Diego |

## 7. Requisitos não funcionais

| ID | Requisito | Origem |
| --- | --- | --- |
| PRD-NFR-01 | Latência: a notificação sai em menos de 10 s depois da mudança de status. O polling de 2 s define um pior caso de cerca de 2 s em condição normal. | [09:02] Marcos, [09:10] Larissa |
| PRD-NFR-02 | Consistência: a mudança de status e o registro do evento são atômicos. Uma falha ao registrar o evento desfaz a mudança. | [09:40] Bruno, [09:41] Diego |
| PRD-NFR-03 | Isolamento: um cliente lento ou fora do ar nunca bloqueia nem desfaz mudanças de status. | [09:04] Bruno |
| PRD-NFR-04 | Entrega at-least-once. O cliente deve deduplicar pelo `X-Event-Id`. | [09:24] Diego, [09:25] Diego |
| PRD-NFR-05 | Ordem garantida só por pedido, enquanto houver um único worker. Não há ordem global. | [09:12] Diego, [09:13] Larissa |
| PRD-NFR-06 | Segurança: a URL do webhook é obrigatoriamente `https`, e `http` é recusada com erro de validação. | [09:23] Sofia |
| PRD-NFR-07 | Segurança: a secret é única por endpoint, sem secret global. | [09:21] Sofia |
| PRD-NFR-08 | Limite de payload de 64 KB. Acima disso, o evento não é enviado e gera erro, sem truncar. | [09:23] Sofia, [09:24] Diego, [09:24] Larissa |
| PRD-NFR-09 | Timeout de 10 s por tentativa de entrega. | [09:42] Diego |
| PRD-NFR-10 | O processamento roda em processo separado da API, com o mesmo banco. | [09:11] Diego |
| PRD-NFR-11 | Controle de acesso: o CRUD é aberto a qualquer usuário autenticado, e o replay da DLQ exige `ADMIN`. | [09:36] Larissa, [09:37] Sofia |
| PRD-NFR-12 | Sem infraestrutura nova: MySQL existente e padrões do projeto. | [09:07] Diego, [09:30] Larissa |

## 8. Decisões e trade-offs principais

| Decisão | Trade-off aceito | ADR |
| --- | --- | --- |
| Outbox no MySQL, na mesma transação da mudança de status | Consistência sem nova infraestrutura, em troca de a tabela crescer | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| Worker separado com polling de 2 s | Simplicidade, em troca de cerca de 2 s de latência e um único worker | [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md) |
| 5 retentativas (1m→12h) e DLQ com replay manual | Absorve quedas de horas, mas o evento pode atrasar até cerca de 15 h | [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |
| HMAC-SHA256, secret por endpoint e rotação com 24 h | Isola vazamentos, em troca de mais complexidade na guarda da secret | [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) |
| At-least-once com `X-Event-Id` | Simplicidade, mas o cliente precisa deduplicar | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| Reuso dos padrões do projeto | Consistência, herdando a falta de métricas e tracing | [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) |
| Payload enxuto em snapshot e filtro na inserção | Fidelidade ao momento da mudança, mas o cliente consulta os itens à parte | [ADR-007](adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md) |

## 9. Dependências

| ID | Dependência | Origem |
| --- | --- | --- |
| PRD-DEP-01 | Revisão de segurança da Sofia, com pelo menos 2 dias úteis antes do deploy, focada em HMAC e geração de secret | [09:46] Sofia, [09:49] Sofia |
| PRD-DEP-02 | Portal de desenvolvedor atualizado por Marcos com a integração, a deduplicação pelo `X-Event-Id` e a consulta de detalhes por `GET /orders/:id` | [09:26] Marcos, [09:40] Marcos, [09:43] Diego |
| PRD-DEP-03 | Sessão de revisão de design (Larissa, Bruno e Diego) antes do início da codificação | [09:50] Larissa |
| PRD-DEP-04 | MySQL e Prisma existentes, com uma nova migration | [09:07] Diego, `prisma/schema.prisma` |
| PRD-DEP-05 | Usuários do OMS que representam os clientes, para autenticar o cadastro | [09:32] Marcos |
| PRD-DEP-06 | Um novo processo (`npm run worker`) no ambiente de execução | [09:11] Larissa |

## 10. Riscos e mitigação

Os riscos vêm da reunião. A probabilidade e o impacto são estimativas do autor a partir do que foi discutido.

| ID | Risco | Probabilidade | Impacto | Mitigação | Origem |
| --- | --- | --- | --- | --- | --- |
| PRD-RISK-01 | Perder a Atlas Comercial por atraso na entrega | Média | Alto | Estimativa de 3 sprints, já com a revisão de segurança. Marcos confirma o prazo com o cliente | [09:00] Marcos, [09:46] Larissa, [09:47] Marcos |
| PRD-RISK-02 | Cliente fora do ar por horas, com eventos acumulando | Alta | Médio | 5 retentativas em cerca de 15 h, DLQ e replay manual | [09:16] Diego, [09:17] Diego |
| PRD-RISK-03 | Vazamento da secret de um cliente, por exemplo em log da aplicação dele | Média | Alto | Secret por endpoint e rotação com 24 h de convivência ([09:21] Sofia). Mascaramento da secret nos nossos logs como proposta derivada do código (`src/shared/logger/index.ts`) | [09:21] Sofia, [09:22] Diego |
| PRD-RISK-04 | Cliente processa o mesmo evento duas vezes por não deduplicar | Média | Médio | `X-Event-Id` documentado em destaque no portal | [09:25] Sofia, [09:26] Marcos |
| PRD-RISK-05 | Rajada de mudanças gerando muitas chamadas seguidas ao mesmo cliente | Média | Médio | Observar com métrica por cliente e decidir sobre rate limiting depois | [09:38] Diego, [09:39] Larissa |
| PRD-RISK-06 | Crescimento contínuo da tabela de outbox | Alta | Baixo | Índices em status e data. O arquivamento fica para fase futura | [09:07] Bruno, [09:08] Diego |
| PRD-RISK-07 | Worker parado, com notificações atrasadas para todos | Baixa | Alto | Processo separado e monitoramento do backlog e da idade do evento pendente mais antigo | [09:11] Diego, FDD §9 |

## 11. Critérios de aceitação

| ID | Critério |
| --- | --- |
| PRD-CA-01 | Os três clientes conseguem cadastrar, listar, editar e remover webhooks pela API. |
| PRD-CA-02 | Uma mudança para um status assinado chega ao endpoint do cliente em menos de 10 s, com assinatura válida. |
| PRD-CA-03 | Uma mudança para um status não assinado não gera notificação. |
| PRD-CA-04 | Uma URL `http` é recusada no cadastro e na edição. |
| PRD-CA-05 | Um endpoint indisponível recebe o evento depois que volta, dentro da janela de retentativas. Depois da janela, o evento aparece na DLQ. |
| PRD-CA-06 | Só ADMIN consegue reprocessar a DLQ, e o replay fica registrado com o usuário. |
| PRD-CA-07 | Depois da rotação, as secrets antiga e nova funcionam por 24 h. Depois disso, só a nova. |
| PRD-CA-08 | O histórico mostra até 100 entregas, com resultado, payload, resposta e tempo. |
| PRD-CA-09 | A revisão de segurança da Sofia foi concluída antes do deploy. |
| PRD-CA-10 | Nenhum item da seção "Fora de escopo" foi implementado. |

## 12. Estratégia de testes e validação

| ID | Nível | O que validar | Base no projeto |
| --- | --- | --- | --- |
| PRD-TEST-01 | Integração da API | CRUD, rotação, histórico e replay, incluindo a recusa do replay para quem não é ADMIN | Suíte de testes de integração existente (`tests/orders.test.ts`). Detalhes no [FDD](FDD.md) §12 |
| PRD-TEST-02 | Integração da transação | Uma falha ao registrar o evento desfaz a mudança de status. O filtro por status assinado funciona | Banco real limpo a cada teste (`tests/setup.ts`) |
| PRD-TEST-03 | Unidade | Assinatura, cálculo dos intervalos de retentativa, limite de 64 KB e montagem do payload | Proposta do autor, para cobrir as regras da reunião |
| PRD-TEST-04 | Worker ponta a ponta | Endpoint de teste respondendo com sucesso, com erro ou lento (acima de 10 s), verificando retentativas e DLQ | Proposta do autor, para cobrir as regras da reunião |
| PRD-TEST-05 | Segurança | Revisão de código do HMAC e da geração de secret pela Sofia (2 dias úteis) | [09:46] Sofia |


**Plano de entrega** (estimativa de Larissa, [09:46] Larissa):

| Etapa | Duração |
| --- | --- |
| Modelagem de outbox e DLQ | 1 sprint |
| Worker e retry | 1 sprint |
| CRUD de configuração e deliveries | ½ sprint |
| Integração com `order.service` e testes ponta a ponta | ½ sprint |
| HMAC, schemas e validações, com a revisão da Sofia no fim | Restante |
| **Total** | **3 sprints** ([09:47] Larissa) |
