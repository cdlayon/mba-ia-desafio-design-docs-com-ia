# Tracker de Rastreabilidade

Cada linha liga um item dos documentos à sua origem.
- **`TRANSCRICAO`:** a localização é o minuto e o falante em `TRANSCRICAO.md`.
- **`CODIGO`:** a localização é o caminho do arquivo no repositório.

Quando um item tem várias falas de apoio, a tabela registra a principal. As demais estão citadas no próprio documento.

Itens marcados como **proposta** nos documentos são detalhes de implementação que a reunião não fechou. No tracker, eles apontam para a fala ou o arquivo que motiva a proposta, e o resumo deixa claro que são propostas.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-PROB-01 | docs/PRD.md | Problema | Clientes fazem polling em GET /orders, o que deixa a integração lenta e cara | TRANSCRICAO | [09:00] Marcos |
| PRD-PROB-02 | docs/PRD.md | Problema | A Atlas pode migrar para um concorrente se não houver entrega até o fim do trimestre | TRANSCRICAO | [09:00] Marcos |
| PRD-PROB-03 | docs/PRD.md | Contexto | O OMS só registra a mudança de status em orders e order_status_history, sem notificação externa | CODIGO | prisma/schema.prisma |
| PRD-CEN-01 | docs/PRD.md | Cenário | Cliente cadastra endpoint assinando SHIPPED e DELIVERED e recebe a secret | TRANSCRICAO | [09:33] Marcos |
| PRD-CEN-02 | docs/PRD.md | Cenário | Mudança para SHIPPED chega ao cliente em cerca de 2 s | TRANSCRICAO | [09:10] Larissa |
| PRD-CEN-03 | docs/PRD.md | Cenário | Endpoint fora do ar 2 h em manutenção recebe o evento pelas retentativas | TRANSCRICAO | [09:16] Diego |
| PRD-CEN-04 | docs/PRD.md | Cenário | Cliente consulta as últimas 100 entregas para diagnóstico | TRANSCRICAO | [09:34] Marcos |
| PRD-CEN-05 | docs/PRD.md | Cenário | ADMIN reprocessa um evento da DLQ, com registro de quem fez | TRANSCRICAO | [09:36] Sofia |
| PRD-CEN-06 | docs/PRD.md | Cenário | Cliente rotaciona a secret depois de vazamento, com 24 h de convivência | TRANSCRICAO | [09:21] Sofia |
| PRD-OBJ-01 | docs/PRD.md | Objetivo / Métrica | Notificação em menos de 10 s depois da mudança de status (p95 como forma de medição proposta) | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo / Métrica | 3 de 3 clientes solicitantes integrados até o fim de novembro | TRANSCRICAO | [09:45] Marcos |
| PRD-OBJ-03 | docs/PRD.md | Objetivo / Métrica | Zero mudanças de status sem evento na outbox | TRANSCRICAO | [09:40] Bruno |
| PRD-OBJ-04 | docs/PRD.md | Objetivo / Métrica | Janela de retentativa de cerca de 15 h antes da DLQ | TRANSCRICAO | [09:17] Diego |
| PRD-OBJ-05 | docs/PRD.md | Objetivo / Métrica | Acompanhar a queda do polling em GET /orders, sem meta numérica fixada | TRANSCRICAO | [09:00] Marcos |
| PRD-OUT-01 | docs/PRD.md | Fora de escopo | Aviso por e-mail quando o webhook falha fica para a próxima fase | TRANSCRICAO | [09:37] Larissa |
| PRD-OUT-02 | docs/PRD.md | Fora de escopo | Dashboard visual descartado, porque o painel é projeto do frontend | TRANSCRICAO | [09:40] Larissa |
| PRD-OUT-03 | docs/PRD.md | Fora de escopo | Rate limiting de saída adiado (observar e decidir depois) | TRANSCRICAO | [09:39] Larissa |
| PRD-OUT-04 | docs/PRD.md | Fora de escopo | Webhooks de entrada descartados, só saída | TRANSCRICAO | [09:02] Marcos |
| PRD-OUT-05 | docs/PRD.md | Fora de escopo | Ordem global e vários workers adiados | TRANSCRICAO | [09:13] Diego |
| PRD-OUT-06 | docs/PRD.md | Fora de escopo | Arquivamento das linhas entregues fora do escopo | TRANSCRICAO | [09:08] Diego |
| PRD-OUT-07 | docs/PRD.md | Fora de escopo | Exactly-once descartado | TRANSCRICAO | [09:25] Diego |
| PRD-OUT-08 | docs/PRD.md | Fora de escopo | Itens do pedido fora do payload | TRANSCRICAO | [09:43] Diego |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastro de webhook (POST) com cliente, URL e status de interesse | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Secret gerada pela plataforma e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | customer_id no body ou no path, sem vir do JWT | TRANSCRICAO | [09:32] Larissa |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Listagem dos webhooks de um cliente (GET) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Edição (PATCH) e remoção (DELETE) de webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Filtro de eventos por lista de status assinados | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Toda mudança de status gera order.status_changed para cada webhook assinante | TRANSCRICAO | [09:40] Bruno |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Notificação assinada com HMAC-SHA256 no header X-Signature | TRANSCRICAO | [09:20] Sofia |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Rotação de secret pela API, com a antiga válida por 24 h | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Retentativas automáticas com intervalos 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | DLQ com payload, motivo e data quando as tentativas se esgotam | TRANSCRICAO | [09:18] Diego |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Replay da DLQ por ADMIN, com registro de quem executou | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-13 | docs/PRD.md | Requisito Funcional | Histórico das últimas 100 entregas por webhook | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-14 | docs/PRD.md | Requisito Funcional | Headers de identificação do evento, assinatura, instante do envio e cadastro de origem | TRANSCRICAO | [09:44] Diego |
| PRD-FR-15 | docs/PRD.md | Requisito Funcional | Payload com os dados básicos do pedido e da mudança, sem itens | TRANSCRICAO | [09:43] Diego |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Latência abaixo de 10 s, com cerca de 2 s pelo polling | TRANSCRICAO | [09:10] Larissa |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Atomicidade entre mudança de status e evento | TRANSCRICAO | [09:41] Diego |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Cliente lento ou fora do ar não bloqueia nem desfaz a mudança de status | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | Entrega at-least-once com deduplicação pelo X-Event-Id | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-05 | docs/PRD.md | Restrição | Ordem só por pedido e só com um worker | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | URL obrigatoriamente https, http recusada na validação | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Secret única por endpoint, sem secret global | TRANSCRICAO | [09:21] Sofia |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Limite de payload de 64 KB, com erro e sem truncar | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-09 | docs/PRD.md | Requisito Não Funcional | Timeout de 10 s por tentativa | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-10 | docs/PRD.md | Requisito Não Funcional | Processamento em processo separado da API | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-11 | docs/PRD.md | Requisito Não Funcional | CRUD para qualquer usuário autenticado, replay só ADMIN | TRANSCRICAO | [09:37] Sofia |
| PRD-NFR-12 | docs/PRD.md | Restrição | Sem infraestrutura nova, usando o MySQL existente | TRANSCRICAO | [09:07] Diego |
| PRD-DEP-01 | docs/PRD.md | Dependência | Revisão de segurança da Sofia, com 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-02 | docs/PRD.md | Dependência | Portal de desenvolvedor documentando a integração e a deduplicação | TRANSCRICAO | [09:26] Marcos |
| PRD-DEP-03 | docs/PRD.md | Dependência | Sessão de revisão de design antes de codar | TRANSCRICAO | [09:50] Larissa |
| PRD-DEP-04 | docs/PRD.md | Dependência | MySQL e Prisma existentes, com nova migration | CODIGO | prisma/schema.prisma |
| PRD-DEP-05 | docs/PRD.md | Dependência | Usuários do OMS que representam o cliente autenticam o cadastro | TRANSCRICAO | [09:32] Marcos |
| PRD-DEP-06 | docs/PRD.md | Dependência | Novo processo npm run worker no ambiente | TRANSCRICAO | [09:11] Larissa |
| PRD-RISK-01 | docs/PRD.md | Risco | Perda da Atlas por atraso. Mitigação: 3 sprints e prazo confirmado | TRANSCRICAO | [09:46] Larissa |
| PRD-RISK-02 | docs/PRD.md | Risco | Cliente fora do ar por horas. Mitigação: 5 retentativas em cerca de 15 h e DLQ | TRANSCRICAO | [09:16] Diego |
| PRD-RISK-03 | docs/PRD.md | Risco | Vazamento de secret. Mitigação: secret por endpoint e rotação | TRANSCRICAO | [09:22] Diego |
| PRD-RISK-04 | docs/PRD.md | Risco | Cliente sem deduplicação. Mitigação: documentação no portal | TRANSCRICAO | [09:25] Sofia |
| PRD-RISK-05 | docs/PRD.md | Risco | Rajada de chamadas a um cliente. Mitigação: observar antes de limitar | TRANSCRICAO | [09:38] Diego |
| PRD-RISK-06 | docs/PRD.md | Risco | Crescimento da outbox. Mitigação: índices e arquivamento futuro | TRANSCRICAO | [09:07] Bruno |
| PRD-RISK-07 | docs/PRD.md | Risco | Worker parado. Mitigação: processo separado; monitoramento do backlog proposto no FDD §9 | TRANSCRICAO | [09:11] Diego |
| PRD-CA-01 | docs/PRD.md | Critério de Aceitação | Clientes cadastram, listam, editam e removem webhooks | TRANSCRICAO | [09:33] Bruno |
| PRD-CA-02 | docs/PRD.md | Critério de Aceitação | Status assinado chega em menos de 10 s, com assinatura válida | TRANSCRICAO | [09:02] Marcos |
| PRD-CA-03 | docs/PRD.md | Critério de Aceitação | Status não assinado não gera notificação | TRANSCRICAO | [09:34] Bruno |
| PRD-CA-04 | docs/PRD.md | Critério de Aceitação | URL http recusada | TRANSCRICAO | [09:23] Sofia |
| PRD-CA-05 | docs/PRD.md | Critério de Aceitação | Retentativas entregam depois da volta do cliente, e depois da janela o evento vai para a DLQ | TRANSCRICAO | [09:17] Larissa |
| PRD-CA-06 | docs/PRD.md | Critério de Aceitação | Replay só por ADMIN, com registro | TRANSCRICAO | [09:36] Larissa |
| PRD-CA-07 | docs/PRD.md | Critério de Aceitação | Secrets antiga e nova válidas por 24 h depois da rotação | TRANSCRICAO | [09:22] Sofia |
| PRD-CA-08 | docs/PRD.md | Critério de Aceitação | Histórico com até 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-CA-09 | docs/PRD.md | Critério de Aceitação | Revisão de segurança concluída antes do deploy | TRANSCRICAO | [09:49] Sofia |
| PRD-CA-10 | docs/PRD.md | Critério de Aceitação | Itens fora de escopo não implementados | TRANSCRICAO | [09:48] Larissa |
| PRD-TEST-01 | docs/PRD.md | Estratégia de Teste | Testes de integração da API com vitest e supertest, no molde existente | CODIGO | tests/orders.test.ts |
| PRD-TEST-02 | docs/PRD.md | Estratégia de Teste | Teste de rollback da transação sobre banco real limpo a cada teste | CODIGO | tests/setup.ts |
| PRD-TEST-03 | docs/PRD.md | Estratégia de Teste | Testes unitários das regras da reunião (proposta do autor), a começar pela assinatura HMAC | TRANSCRICAO | [09:22] Sofia |
| PRD-TEST-04 | docs/PRD.md | Estratégia de Teste | Teste ponta a ponta do worker (proposta do autor), cobrindo o timeout de 10 s | TRANSCRICAO | [09:42] Diego |
| PRD-TEST-05 | docs/PRD.md | Estratégia de Teste | Revisão de código de segurança pela Sofia | TRANSCRICAO | [09:46] Sofia |
| PRD-PLAN-01 | docs/PRD.md | Planejamento | Estimativa: outbox e DLQ 1 sprint, worker 1, CRUD ½, integração ½, total 3 sprints | TRANSCRICAO | [09:46] Larissa |
| RFC-META-01 | docs/RFC.md | Metadado | Revisores = participantes da reunião. A revisão do design foi combinada por Larissa | TRANSCRICAO | [09:50] Larissa |
| RFC-CTX-01 | docs/RFC.md | Contexto | changeStatus já roda numa transação pesada (pedido, histórico, estoque) | CODIGO | src/modules/orders/order.service.ts |
| RFC-PROP-01 | docs/RFC.md | Decisão | Evento gravado na mesma transação da mudança de status | TRANSCRICAO | [09:06] Diego |
| RFC-PROP-02 | docs/RFC.md | Decisão | Envio fora da transação, por worker separado em polling | TRANSCRICAO | [09:11] Diego |
| RFC-ACC-01 | docs/RFC.md | Restrição | CRUD de configuração liberado para qualquer usuário autenticado | TRANSCRICAO | [09:36] Marcos |
| RFC-ACC-02 | docs/RFC.md | Suposição | Rotação e histórico com o mesmo acesso do CRUD, assumido pelo autor por extensão do "resto do CRUD" | TRANSCRICAO | [09:36] Marcos |
| RFC-ACC-03 | docs/RFC.md | Decisão | Replay da DLQ só para ADMIN | TRANSCRICAO | [09:36] Larissa |
| RFC-ALT-01 | docs/RFC.md | Alternativa descartada | Disparo HTTP síncrono no changeStatus | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa descartada | Redis Streams ou fila externa (overengineering) | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa descartada | Trigger no MySQL para acordar o worker | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa descartada | Worker no mesmo processo da API | TRANSCRICAO | [09:11] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa descartada | Retry indefinido | TRANSCRICAO | [09:15] Diego |
| RFC-ALT-06 | docs/RFC.md | Alternativa descartada | Só 3 tentativas | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-07 | docs/RFC.md | Alternativa descartada | Status failed na outbox em vez de DLQ separada | TRANSCRICAO | [09:18] Diego |
| RFC-ALT-08 | docs/RFC.md | Alternativa descartada | Secret global da plataforma | TRANSCRICAO | [09:21] Sofia |
| RFC-ALT-09 | docs/RFC.md | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-10 | docs/RFC.md | Alternativa descartada | Montar o payload no envio, guardando só o order_id | TRANSCRICAO | [09:52] Larissa |
| RFC-Q-01 | docs/RFC.md | Questão em aberto | Rate limiting de saída: observar e decidir depois | TRANSCRICAO | [09:39] Diego |
| RFC-Q-02 | docs/RFC.md | Questão em aberto | Escalar para vários workers (particionar ou usar lock) | TRANSCRICAO | [09:13] Bruno |
| RFC-Q-03 | docs/RFC.md | Questão em aberto | E-mail de aviso numa próxima fase | TRANSCRICAO | [09:38] Marcos |
| RFC-Q-04 | docs/RFC.md | Questão em aberto | Arquivamento das linhas entregues depois de cerca de 30 dias | TRANSCRICAO | [09:08] Diego |
| RFC-Q-05 | docs/RFC.md | Questão em aberto | Restringir as permissões do CRUD mais à frente | TRANSCRICAO | [09:37] Sofia |
| RFC-Q-06 | docs/RFC.md | Questão em aberto | customer_id no body ou no path | TRANSCRICAO | [09:32] Larissa |
| RFC-Q-07 | docs/RFC.md | Questão em aberto (análise) | Ordem por pedido durante as retentativas | TRANSCRICAO | [09:12] Diego |
| RFC-Q-08 | docs/RFC.md | Questão em aberto (análise) | Assinatura no grace period e X-Timestamp fora do HMAC | TRANSCRICAO | [09:44] Diego |
| RFC-Q-09 | docs/RFC.md | Questão em aberto (análise) | Contagem de envios: 1+5 ou 5 no total | TRANSCRICAO | [09:48] Larissa |
| RFC-Q-10 | docs/RFC.md | Questão em aberto (análise) | Cifragem da secret em repouso, a levar à revisão de geração de secret da Sofia | TRANSCRICAO | [09:46] Sofia |
| RFC-Q-11 | docs/RFC.md | Questão em aberto (análise) | create() grava null → PENDING, mas sem webhook nesta fase | CODIGO | src/modules/orders/order.service.ts |
| RFC-Q-12 | docs/RFC.md | Questão em aberto (análise) | Recuperar eventos presos no estado "processando" (estado citado por Diego) depois de crash do worker | TRANSCRICAO | [09:08] Diego |
| RFC-IMP-01 | docs/RFC.md | Impacto | O contrato de PATCH /orders/:id/status não muda | CODIGO | src/modules/orders/order.routes.ts |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Outbox no MySQL na mesma transação de changeStatus | TRANSCRICAO | [09:08] Larissa |
| ADR-001-D1 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Falha ao inserir na outbox desfaz a mudança de status | TRANSCRICAO | [09:40] Bruno |
| ADR-001-D2 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Índices em status e created_at, leitura em lote pequeno | TRANSCRICAO | [09:08] Diego |
| ADR-001-D3 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | IDs UUID, como no resto do projeto | TRANSCRICAO | [09:51] Larissa |
| ADR-001-C1 | docs/adrs/ADR-001-outbox-no-mysql.md | Contexto | changeStatus usa prisma.$transaction com o tx client | CODIGO | src/modules/orders/order.service.ts |
| ADR-001-C2 | docs/adrs/ADR-001-outbox-no-mysql.md | Contexto | Banco MySQL via Prisma; models de entidade com UUID Char(36) | CODIGO | prisma/schema.prisma |
| ADR-002 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Decisão | Worker em polling a cada 2 s | TRANSCRICAO | [09:09] Diego |
| ADR-002-D1 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Decisão | src/worker.ts e npm run worker como novo entry-point | TRANSCRICAO | [09:11] Larissa |
| ADR-002-D2 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Decisão | PrismaClient próprio por processo, com a mesma DATABASE_URL | TRANSCRICAO | [09:30] Bruno |
| ADR-002-D3 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Trade-off | Latência de até cerca de 2 s aceita | TRANSCRICAO | [09:10] Marcos |
| ADR-002-C1 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Contexto | src/server.ts é o único entry-point e trata SIGINT/SIGTERM | CODIGO | src/server.ts |
| ADR-002-C2 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Contexto | createPrismaClient() disponível para criar instância | CODIGO | src/config/database.ts |
| ADR-003 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Decisão | Backoff exponencial com teto e falha permanente para a DLQ | TRANSCRICAO | [09:15] Diego |
| ADR-003-D1 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Decisão | Intervalos 1m/5m/30m/2h/12h, quase 15 h no total | TRANSCRICAO | [09:17] Diego |
| ADR-003-D2 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Decisão | DLQ em tabela webhook_dead_letter com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| ADR-003-D3 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Decisão | Replay manual que recoloca o evento na outbox como pendente | TRANSCRICAO | [09:18] Diego |
| ADR-003-T1 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Trade-off | Atraso de até cerca de 15 h aceito pelo PM | TRANSCRICAO | [09:17] Marcos |
| ADR-004 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256 sobre o corpo, com secret por endpoint e rotação com 24 h | TRANSCRICAO | [09:22] Sofia |
| ADR-004-D1 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | Tabela de configuração com url, secret, customer_id e ativo | TRANSCRICAO | [09:21] Bruno |
| ADR-004-D2 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Restrição | TLS obrigatório, validado no schema Zod | TRANSCRICAO | [09:23] Sofia |
| ADR-004-C1 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Contexto | redactPaths do logger não inclui secret (proposta de incluir) | CODIGO | src/shared/logger/index.ts |
| ADR-005 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | At-least-once com X-Event-Id (UUID gerado na outbox) | TRANSCRICAO | [09:25] Diego |
| ADR-005-T1 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Trade-off | A responsabilidade de deduplicar fica com o cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-005-D1 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | Garantia documentada em destaque no portal | TRANSCRICAO | [09:26] Marcos |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Reuso máximo: AppError, Pino, error middleware, módulos, Zod e códigos | TRANSCRICAO | [09:30] Larissa |
| ADR-006-D1 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Módulo src/modules/webhooks com controller, service, repository, routes e schemas | TRANSCRICAO | [09:27] Bruno |
| ADR-006-D2 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Códigos de erro com prefixo WEBHOOK_ | TRANSCRICAO | [09:29] Larissa |
| ADR-006-D3 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | publishWebhookEvent(tx, order, fromStatus, toStatus) sem injetar repository | TRANSCRICAO | [09:41] Bruno |
| ADR-006-D4 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | requireRole existente no replay da DLQ | TRANSCRICAO | [09:36] Larissa |
| ADR-006-C1 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Contexto | AppError com statusCode, errorCode e details | CODIGO | src/shared/errors/app-error.ts |
| ADR-006-C2 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Contexto | NotFoundError fixa o código NOT_FOUND | CODIGO | src/shared/errors/http-errors.ts |
| ADR-006-C3 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Contexto | validate converte ZodError em VALIDATION_ERROR | CODIGO | src/middlewares/validate.middleware.ts |
| ADR-006-C4 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Contexto | errorMiddleware trata AppError, ZodError e Prisma P2002/P2025 | CODIGO | src/middlewares/error.middleware.ts |
| ADR-006-C5 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Contexto | authenticate e requireRole(...roles) | CODIGO | src/middlewares/auth.middleware.ts |
| ADR-007 | docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md | Decisão | Payload montado na inserção (snapshot) | TRANSCRICAO | [09:52] Larissa |
| ADR-007-D1 | docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md | Decisão | Filtro de status na inserção da outbox | TRANSCRICAO | [09:34] Bruno |
| ADR-007-D2 | docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md | Decisão | Payload enxuto, sem items | TRANSCRICAO | [09:44] Bruno |
| FDD-OBJ-01 | docs/FDD.md | Objetivo técnico | Nenhum status comitado sem evento e nenhum evento sem commit | TRANSCRICAO | [09:06] Diego |
| FDD-OBJ-02 | docs/FDD.md | Objetivo técnico | Primeira tentativa em menos de 10 s | TRANSCRICAO | [09:02] Marcos |
| FDD-OBJ-03 | docs/FDD.md | Objetivo técnico | Cliente lento não afeta a API de pedidos | TRANSCRICAO | [09:04] Bruno |
| FDD-OBJ-04 | docs/FDD.md | Objetivo técnico | X-Event-Id estável entre retentativas e replays | TRANSCRICAO | [09:25] Diego |
| FDD-OBJ-05 | docs/FDD.md | Objetivo técnico | Toda requisição de saída assinada | TRANSCRICAO | [09:22] Sofia |
| FDD-OBJ-06 | docs/FDD.md | Objetivo técnico | Reuso dos padrões, sem infraestrutura nem dependência nova | TRANSCRICAO | [09:30] Larissa |
| FDD-DADOS-01 | docs/FDD.md | Modelo de dados | Estados da outbox: PENDING, PROCESSING, DELIVERED, FAILED | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-02 | docs/FDD.md | Modelo de dados | id da outbox = event_id (UUID) | TRANSCRICAO | [09:25] Diego |
| FDD-DADOS-03 | docs/FDD.md | Modelo de dados | Lista de status em Json, como Customer.address; convenção camelCase e @@map | CODIGO | prisma/schema.prisma |
| FDD-FLUXO-01 | docs/FDD.md | Fluxo | publishWebhookEvent chamado depois de orderStatusHistory.create, dentro do $transaction | CODIGO | src/modules/orders/order.service.ts |
| FDD-FLUXO-02 | docs/FDD.md | Fluxo | Inserção só para webhooks do cliente que assinam o status, com uma linha por assinante | TRANSCRICAO | [09:34] Bruno |
| FDD-FLUXO-03 | docs/FDD.md | Fluxo | Worker lê os PENDING mais antigos em lote e processa em sequência | TRANSCRICAO | [09:12] Diego |
| FDD-FLUXO-04 | docs/FDD.md | Fluxo | Limite de 64 KB checado no worker, para não desfazer a mudança de status (proposta) | TRANSCRICAO | [09:04] Bruno |
| FDD-FLUXO-05 | docs/FDD.md | Fluxo | Tabela de retry com atrasos acumulados até 14 h 36 min | TRANSCRICAO | [09:17] Diego |
| FDD-FLUXO-06 | docs/FDD.md | Fluxo | Ida para a DLQ: outbox FAILED e insert em webhook_dead_letter | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-07 | docs/FDD.md | Fluxo | Replay com mesmo event_id e log de auditoria com userId | TRANSCRICAO | [09:36] Sofia |
| FDD-FLUXO-08 | docs/FDD.md | Fluxo | Rotação: secret atual vira previousSecret com validade de 24 h | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | POST /api/v1/webhooks → 201 com secret | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | GET /api/v1/customers/:customerId/webhooks → 200 paginado (proposta de path) | TRANSCRICAO | [09:32] Larissa |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | PATCH /api/v1/webhooks/:id → 200 | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | DELETE /api/v1/webhooks/:id → 204 | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | POST /api/v1/webhooks/:id/secret/rotate → 200 (proposta de path) | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | GET /api/v1/webhooks/:id/deliveries → 200 com as últimas 100 | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | POST /api/v1/admin/webhooks/dead-letter/:id/replay → 202 | TRANSCRICAO | [09:35] Diego |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | Requisição de saída com X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id e Content-Type | TRANSCRICAO | [09:44] Diego |
| FDD-CONTRATO-09 | docs/FDD.md | Contrato | Corpo de erro { error: { code, message, details } } | CODIGO | src/middlewares/error.middleware.ts |
| FDD-CONTRATO-10 | docs/FDD.md | Contrato | Listagem paginada { data, pagination } via paginated() | CODIGO | src/shared/http/response.ts |
| FDD-CONTRATO-11 | docs/FDD.md | Contrato | Rotas sob /api/v1 | CODIGO | src/app.ts |
| FDD-ERR-01 | docs/FDD.md | Erro | WEBHOOK_NOT_FOUND (404) | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-02 | docs/FDD.md | Erro | WEBHOOK_INVALID_URL (400, via detalhe de VALIDATION_ERROR) | TRANSCRICAO | [09:23] Sofia |
| FDD-ERR-03 | docs/FDD.md | Erro | WEBHOOK_SECRET_REQUIRED (worker, para a DLQ) | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-04 | docs/FDD.md | Erro | WEBHOOK_PAYLOAD_TOO_LARGE (64 KB, sem retry) | TRANSCRICAO | [09:24] Diego |
| FDD-ERR-05 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_TIMEOUT (10 s, com retry) | TRANSCRICAO | [09:42] Diego |
| FDD-ERR-06 | docs/FDD.md | Erro | WEBHOOK_RETRIES_EXHAUSTED (para a DLQ) | TRANSCRICAO | [09:15] Diego |
| FDD-ERR-07 | docs/FDD.md | Erro | WEBHOOK_DEAD_LETTER_NOT_FOUND e WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED (proposta) | TRANSCRICAO | [09:18] Diego |
| FDD-ERR-08 | docs/FDD.md | Erro | UNAUTHORIZED e FORBIDDEN reaproveitados do middleware de auth | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-RES-01 | docs/FDD.md | Resiliência | Timeout de 10 s com AbortSignal.timeout no fetch nativo | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Resiliência | Fallback final em DLQ e replay, sem e-mail | TRANSCRICAO | [09:37] Larissa |
| FDD-RES-03 | docs/FDD.md | Resiliência | Variáveis WEBHOOK_* validadas no envSchema (proposta) | CODIGO | src/config/env.ts |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Logs estruturados no Pino existente | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-02 | docs/FDD.md | Observabilidade | Log de auditoria do replay com userId | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-03 | docs/FDD.md | Observabilidade | Métrica de latência (p95 como proposta de medição) com alvo abaixo de 10 s | TRANSCRICAO | [09:02] Marcos |
| FDD-OBS-04 | docs/FDD.md | Observabilidade | Métrica de chamadas por cliente por minuto para decidir rate limiting (proposta) | TRANSCRICAO | [09:39] Larissa |
| FDD-OBS-05 | docs/FDD.md | Observabilidade | Tracing por IDs de correlação, com X-Request-Id existente | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-OBS-06 | docs/FDD.md | Observabilidade | X-Webhook-Id identifica o cadastro na correlação | TRANSCRICAO | [09:44] Sofia |
| FDD-INT-01 | docs/FDD.md | Integração | order.status.ts não muda; só transições válidas emitem evento | CODIGO | src/modules/orders/order.status.ts |
| FDD-INT-02 | docs/FDD.md | Integração | Montagem das rotas /webhooks, /customers/:customerId/webhooks e /admin/webhooks | CODIGO | src/routes/index.ts |
| FDD-INT-03 | docs/FDD.md | Integração | Instanciar o módulo em buildControllers | CODIGO | src/app.ts |
| FDD-INT-04 | docs/FDD.md | Integração | Script worker no mesmo molde de dev e start | CODIGO | package.json |
| FDD-INT-05 | docs/FDD.md | Integração | Reuso de bootstrapAuthenticatedUser, createTestCustomer e createTestProduct | CODIGO | tests/helpers/factories.ts |
| FDD-INT-06 | docs/FDD.md | Integração | requireRole('ADMIN') no molde de user.routes.ts | CODIGO | src/modules/users/user.routes.ts |
| FDD-INT-07 | docs/FDD.md | Integração | Worker usa a instância prisma exportada (nota sobre createPrismaClient) | CODIGO | src/config/database.ts |
| FDD-DEP-01 | docs/FDD.md | Dependência | Node 20 (fetch, AbortSignal.timeout, crypto) e uuid já presentes | CODIGO | package.json |
| FDD-DEP-02 | docs/FDD.md | Dependência | MySQL 8.0 em Docker | CODIGO | docker-compose.yml |
| FDD-CA-01 | docs/FDD.md | Critério de Aceite técnico | Erro em publishWebhookEvent desfaz changeStatus | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-02 | docs/FDD.md | Critério de Aceite técnico | Uma linha por assinante e nenhuma para status não assinado | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-03 | docs/FDD.md | Critério de Aceite técnico | Payload sem itens e imutável | TRANSCRICAO | [09:52] Diego |
| FDD-CA-04 | docs/FDD.md | Critério de Aceite técnico | DELIVERED em até 10 s com polling de 2 s | TRANSCRICAO | [09:10] Larissa |
| FDD-CA-05 | docs/FDD.md | Critério de Aceite técnico | 5 headers e HMAC válido | TRANSCRICAO | [09:44] Diego |
| FDD-CA-06 | docs/FDD.md | Critério de Aceite técnico | Agendamentos 1m/5m/30m/2h/12h e DLQ | TRANSCRICAO | [09:17] Larissa |
| FDD-CA-07 | docs/FDD.md | Critério de Aceite técnico | Replay: 403 para OPERATOR, 202 para ADMIN e log de auditoria | TRANSCRICAO | [09:36] Sofia |
| FDD-CA-08 | docs/FDD.md | Critério de Aceite técnico | URL http recusada com detalhe WEBHOOK_INVALID_URL | TRANSCRICAO | [09:23] Sofia |
| FDD-CA-09 | docs/FDD.md | Critério de Aceite técnico | Payload acima de 64 KB vai para a DLQ | TRANSCRICAO | [09:24] Larissa |
| FDD-CA-10 | docs/FDD.md | Critério de Aceite técnico | Duas secrets válidas até o fim do grace period | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-11 | docs/FDD.md | Critério de Aceite técnico | Histórico com no máximo 100 registros | TRANSCRICAO | [09:34] Marcos |
| FDD-CA-12 | docs/FDD.md | Critério de Aceite técnico | Nenhuma secret em logs ou respostas (redact proposto a partir do logger existente) | CODIGO | src/shared/logger/index.ts |
| FDD-CA-13 | docs/FDD.md | Critério de Aceite técnico | Prefixo WEBHOOK_ e error middleware inalterado | TRANSCRICAO | [09:29] Bruno |
| FDD-RISK-01 | docs/FDD.md | Risco técnico | Reenvio depois de crash, aceito pela garantia at-least-once | TRANSCRICAO | [09:24] Diego |
| FDD-RISK-02 | docs/FDD.md | Risco técnico | Carga do polling no MySQL | TRANSCRICAO | [09:07] Bruno |
| FDD-RISK-03 | docs/FDD.md | Risco técnico | Eventos de um pedido fora de ordem durante as retentativas | TRANSCRICAO | [09:13] Larissa |
| FDD-DADOS-04 | docs/FDD.md | Modelo de dados | Tabela de histórico por tentativa (sucesso, payload, resposta, tempo) | TRANSCRICAO | [09:34] Marcos |
| FDD-DADOS-05 | docs/FDD.md | Modelo de dados | previousSecret e previousSecretExpiresAt para o grace period de 24 h | TRANSCRICAO | [09:21] Sofia |
| FDD-DADOS-06 | docs/FDD.md | Modelo de dados | DLQ sem FK, para preservar a evidência depois da remoção do endpoint (proposta) | TRANSCRICAO | [09:18] Diego |
| FDD-ERR-09 | docs/FDD.md | Erro | WEBHOOK_CUSTOMER_NOT_FOUND (404), seguindo o prefixo do módulo | TRANSCRICAO | [09:29] Larissa |
| FDD-ERR-10 | docs/FDD.md | Erro | WEBHOOK_INVALID_EVENTS (400, via detalhe de VALIDATION_ERROR) para lista de status vazia ou inválida | TRANSCRICAO | [09:33] Marcos |
| FDD-ERR-11 | docs/FDD.md | Erro | WEBHOOK_SECRET_ROTATION_IN_PROGRESS (409), no máximo duas secrets válidas (proposta) | TRANSCRICAO | [09:21] Sofia |
| FDD-ERR-12 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_FAILED: status diferente de 2xx ou erro de rede, com retry | TRANSCRICAO | [09:14] Larissa |
| FDD-ERR-13 | docs/FDD.md | Erro | WEBHOOK_ENDPOINT_INACTIVE: endpoint desativado depois da inserção vai para a DLQ (proposta) | TRANSCRICAO | [09:21] Bruno |
| FDD-ERR-14 | docs/FDD.md | Erro | Classes próprias porque NotFoundError fixa o código NOT_FOUND | CODIGO | src/shared/errors/http-errors.ts |
| FDD-RES-04 | docs/FDD.md | Resiliência | Polling de 2 s com lote pequeno (tamanho 20 proposto) | TRANSCRICAO | [09:08] Diego |
| FDD-RES-05 | docs/FDD.md | Resiliência | Reserva condicional por status, mantendo um único worker (proposta) | TRANSCRICAO | [09:12] Diego |
| FDD-RES-06 | docs/FDD.md | Resiliência | Desligamento com SIGINT/SIGTERM e $disconnect no molde do servidor | CODIGO | src/server.ts |
| FDD-OBS-07 | docs/FDD.md | Observabilidade | Log webhook_secret_rotated sem expor a secret | TRANSCRICAO | [09:21] Sofia |
| FDD-OBS-08 | docs/FDD.md | Observabilidade | Logs worker_started e worker_stopped no molde de server_started e shutdown_initiated | CODIGO | src/server.ts |
| FDD-OBS-09 | docs/FDD.md | Observabilidade | Log webhook_moved_to_dead_letter com o motivo | TRANSCRICAO | [09:18] Diego |
| FDD-OBS-10 | docs/FDD.md | Observabilidade | Sem stack de métricas ou tracing no projeto; zero dependência nova (derivado) | CODIGO | package.json |
| FDD-INT-08 | docs/FDD.md | Integração | Limpeza das tabelas webhook_* no beforeEach, antes de order e customer | CODIGO | tests/setup.ts |
| FDD-INT-09 | docs/FDD.md | Integração | Incluir *.secret e *.previousSecret em redactPaths (proposta) | CODIGO | src/shared/logger/index.ts |
| FDD-INT-10 | docs/FDD.md | Integração | Webhook*Error no molde de InvalidStatusTransitionError e InsufficientStockError | CODIGO | src/shared/errors/http-errors.ts |
| FDD-INT-11 | docs/FDD.md | Integração | changeStatus chama publishWebhookEvent com o tx; create não muda | TRANSCRICAO | [09:41] Bruno |
| FDD-RISK-04 | docs/FDD.md | Risco técnico | Evento preso em PROCESSING depois de crash (recuperação por lockedAt, proposta) | TRANSCRICAO | [09:08] Diego |
| FDD-RISK-05 | docs/FDD.md | Risco técnico | Transação de changeStatus mais lenta, com uma consulta e um createMany a mais | CODIGO | src/modules/orders/order.service.ts |
| FDD-RISK-06 | docs/FDD.md | Risco técnico | Outbox crescendo sem arquivamento nesta fase | TRANSCRICAO | [09:08] Diego |
| FDD-RISK-07 | docs/FDD.md | Risco técnico | Secret em logs ou respostas | CODIGO | src/shared/logger/index.ts |
| FDD-RISK-08 | docs/FDD.md | Risco técnico | Avalanche de chamadas para um cliente, a observar | TRANSCRICAO | [09:38] Diego |
