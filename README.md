# Da Reunião ao Documento: Design Docs do Sistema de Webhooks

Entrega do desafio **"Da Reunião ao Documento: Design Docs Gerados por IA"** do MBA em Engenharia de Software com IA (Full Cycle). O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Sobre o desafio

Uma empresa que opera um Order Management System (OMS) em Node.js, TypeScript, Prisma e MySQL decidiu, numa reunião de cerca de 55 minutos, construir um **sistema de webhooks de saída**. Ele notifica clientes B2B quando o status de um pedido muda. O único registro da reunião é a transcrição (`TRANSCRICAO.md`). A tarefa foi transformar essa conversa e o código existente num pacote de design docs acionável: PRD, RFC, FDD, de 5 a 8 ADRs e um tracker que liga cada item à origem. O código da aplicação não podia ser alterado.

A parte difícil não foi escrever, e sim **filtrar**. A reunião mistura decisões fechadas, requisitos explícitos, ideias descartadas (e-mail, dashboard, Redis, exactly-once), pontos adiados (rate limiting, vários workers) e detalhes secundários. Foi preciso garantir duas coisas:
- nada descartado vira requisito;
- todo detalhe que a reunião não fechou aparece marcado como **proposta**, em vez de parecer decisão.

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
| --- | --- |
| **Kiro (agente no IDE, modelo em modo Auto)** | Ferramenta principal de produção. Leu o enunciado, a transcrição e o código, mapeou os pontos de integração e redigiu os ADRs, o RFC, o FDD, o PRD e o Tracker |
| **Subagente revisor do Kiro (`general-task-execution`)** | Revisor independente, em contexto limpo, sem o viés de quem escreveu. Fez dois ciclos de auditoria contra a transcrição, o código e os critérios de aceite. Não editava arquivos, só reportava |
| **Scripts PowerShell gerados pelo Kiro** | Validação automática e repetível. Conferem se cada `[hh:mm] Nome` existe como fala real, se cada caminho `CODIGO` existe, os percentuais do Tracker, a cobertura de IDs, links quebrados e seções obrigatórias dos ADRs |

## Workflow adotado

Segui a ordem sugerida no enunciado, com um ciclo de revisão e validação depois de cada rodada de escrita:

1. **Contextualização.** Baixei o repositório base e pedi ao Kiro que lesse o enunciado completo, a transcrição inteira e os arquivos de código que os documentos precisariam citar:
   - `order.service.ts` e `order.status.ts`;
   - as classes de erro;
   - os middlewares `auth`, `error`, `validate` e `request-logger`;
   - logger, `config`, `app.ts`, `routes/index.ts`, `server.ts` e o schema Prisma;
   - os testes.
2. **Inventário da reunião.** Antes de escrever, o Kiro separou o que a reunião fechou, o que descartou, o que adiou e o que ficou ambíguo, tudo com minuto e falante.
3. **ADRs primeiro (7).** As 6 decisões principais e uma secundária sobre o payload, que muda o desenho da outbox.
4. **RFC.** Proposta em nível de arquitetura, com 10 alternativas descartadas e 12 questões em aberto: 6 da reunião e 6 encontradas na análise.
5. **FDD.** Modelo de dados, fluxos, 8 contratos, matriz de erros `WEBHOOK_*`, resiliência, observabilidade e a seção de integração com mais de 15 arquivos reais.
6. **PRD.** Consolidação de produto a partir dos documentos anteriores.
7. **Revisão independente 1**, seguida de correções.
8. **Tracker**, montado varrendo os documentos já corrigidos, e validação por script.
9. **Revisão independente 2**, seguida de correções e de um Tracker ampliado.
10. **Validação final por script e este README.**

**Regras fixas que dei à IA em todas as rodadas:**
- Toda afirmação de requisito ou decisão leva `[hh:mm] Nome` ou o caminho de arquivo.
- Itens descartados ou adiados só aparecem em "Fora de escopo" ou "Questões em aberto".
- Todo detalhe necessário para implementar que a reunião não fechou leva a marca **(proposta)**.
- Cada documento fica na sua altura: o RFC não repete o FDD, e o PRD não desce a nomes de função.

## Prompts customizados

**Prompt 1: regras de produção dadas ao agente antes da primeira geração.** Foi adaptado do enunciado, com as restrições que eu queria impor.

```text
Contexto: você tem acesso ao repositório (src/, prisma/, tests/), ao TRANSCRICAO.md e ao
enunciado (README.md). Vamos produzir PRD, RFC, FDD, 5–8 ADRs e TRACKER para o sistema de
webhooks, nessa ordem: ADRs → RFC → FDD → PRD → Tracker.

Regras obrigatórias:
1. Antes de escrever, liste com [hh:mm] Nome: (a) decisões fechadas, (b) requisitos explícitos,
   (c) itens DESCARTADOS, (d) itens ADIADOS, (e) pontos ambíguos ou contraditórios.
2. Toda afirmação de requisito/decisão/restrição deve citar [hh:mm] Nome ou o caminho real do
   arquivo. Se não houver origem, não escreva — ou marque explicitamente como "(proposta)".
3. Itens de (c) e (d) só podem aparecer em "Fora de escopo" ou "Questões em aberto".
4. Ao citar código, confira no arquivo: nomes de funções, classes, códigos de erro e
   comportamento real (ex.: o que o validate.middleware faz com ZodError).
5. Respeite a altura de cada documento: RFC fala em decisão (2–4 páginas), FDD em
   implementação, PRD em produto. Não duplique conteúdo entre eles.
6. Arquivos que ainda não existem (módulo webhooks, worker) devem ser marcados como "(novo)".
```

**Prompt 2: revisão independente (ciclo 1), enviado ao subagente em contexto limpo.**

```text
Você é um revisor técnico rigoroso. NÃO edite nenhum arquivo. Apenas leia e reporte.
Fontes de verdade: TRANSCRICAO.md, código em src/, prisma/, tests/, package.json, e README.md
(seção "Critérios de Aceite"). Documentos: docs/PRD.md, docs/RFC.md, docs/FDD.md, docs/adrs/*.

1. ATRIBUIÇÕES: para CADA citação [hh:mm] Nome, verifique se aquele falante, naquele minuto,
   disse algo que sustenta a afirmação. Liste todas as incorretas.
2. CONTRADIÇÕES com a transcrição ou o código (valores, papéis de acesso, tabelas, endpoints).
3. VAZAMENTO DE ESCOPO: algum item descartado/adiado (e-mail, dashboard, rate limiting, inbound,
   multi-worker, arquivamento, exactly-once, itens no payload) virou requisito?
4. CÓDIGO: caminhos citados que não existem e não estão marcados como novos; afirmações sobre
   funções/classes/comportamentos que não batem com o código.
5. CRITÉRIOS DE ACEITE: atende / não atende, item por item.
6. QUALIDADE: trechos vagos, genéricos ou duplicados entre documentos.
Formato: arquivo, trecho, problema, correção sugerida. Termine com um veredito.
```

**Prompt 3: revisão de regressão (ciclo 2).** O revisor recebe a lista de problemas do ciclo 1 e confere cada um.

```text
Numa revisão anterior foram apontados os problemas (a)–(p) abaixo, que o autor diz ter
corrigido. [lista dos 16 problemas]
1. Para cada item: RESOLVIDO / NÃO RESOLVIDO, com o trecho atual como evidência.
2. TRACKER: amostre ≥ 40 linhas (todas as de Fonte=CODIGO) e verifique se a Localização
   sustenta o Conteúdo; confira formato e percentuais exigidos.
3. Procure NOVOS problemas introduzidos pelas correções (contradições entre documentos,
   links quebrados, IDs inexistentes).
4. Rode de novo a checklist completa de Critérios de Aceite.
Termine com a lista do que AINDA precisa ser corrigido (ou diga explicitamente que nada).
```

## Iterações e ajustes

Foram **4 iterações principais**: primeira geração, revisão 1 com correções, Tracker com validação por script, e revisão 2 com correções e validação final.

**Iteração 1: primeira geração.** Os ADRs, o RFC, o FDD e o PRD saíram completos, mas a IA cometeu erros típicos:
- **Rótulo no documento errado.** Usou um ID do PRD (`PRD-PROB-01`) dentro do RFC. Corrigi na hora.
- **Formato de nome que contradizia o exigido.** O `docs/adrs/README.md` do boilerplate sugeria `0001-titulo.md`, mas o desafio exige `ADR-NNN-...`. Reescrevi o arquivo como índice.

**Iteração 2: revisão independente 1.** O revisor aprovou com ressalvas e apontou problemas concretos:
- **Citações que não sustentavam a afirmação.**
  - A frase "mascarar a secret nos logs" citava `[09:22] Diego`, mas Diego só contou que *um cliente* vazou a secret no log dele. Virou **proposta derivada do código** (`redactPaths` em `src/shared/logger/index.ts`).
  - "Nenhuma dependência nova" foi atribuída a Bruno, que só falou do logger.
  - `GET /orders/:id` foi atribuído a Marcos, quando quem falou foi Diego às 09:43.
- **Invenção apresentada como fato.**
  - O "p95 abaixo de 10 s" foi apresentado como dito na reunião, que só falou em "abaixo de 10 s".
  - A IA criou um teste de "integração assistida com os clientes" (PRD-TEST-06) que ninguém mencionou. Foi removido.
- **Contagem de tentativas.** A IA tratou como fechada uma divergência real. Diego fala em "quase 15 horas entre primeira falha e última tentativa", o que só fecha com 1 envio inicial mais 5 retentativas. Larissa resume como "total 5 tentativas". O ADR-003 passou a registrar a divergência e a RFC-Q-09 pede confirmação.
- **Afirmações erradas sobre o código.**
  - "Todos os models usam UUID" é falso, porque `OrderNumberSequence` usa `Int`.
  - A IA disse que `InvalidStatusTransitionError` herda direto de `AppError`, mas ele herda de `ConflictError`.
  - "Listas ficam em Json, como `Customer.address`" está errado, porque `address` é um objeto.
- **Contrato que contrariava a reunião.** A listagem usava `?customerId=` na query string, mas Larissa disse "no body ou no path". A listagem foi para o path, `/customers/:customerId/webhooks`.
- **Altura dos documentos.** O RFC repetia headers e fluxo do FDD, então reescrevi a seção 3 só com princípios e links para os ADRs.

**Iteração 3: Tracker e validação por script.** Montei o Tracker com 215 linhas e validei com script:
- se cada `[hh:mm] Nome` existe como fala;
- se cada caminho `CODIGO` existe;
- os percentuais;
- se cada ID tem linha.

O script mostrou que 5 caminhos novos (`webhook.schemas.ts`, `webhook.errors.ts`, `src/worker.ts` e outros) apareciam no FDD sem a marca "(novo)". Esse é exatamente o critério "nenhum arquivo citado inexistente".

**Iteração 4: revisão independente 2.** A revisão de regressão confirmou 12 das 16 correções e encontrou **problemas que as próprias correções criaram**:
- **Endpoint fantasma.** O FDD §10 ainda citava `GET /webhooks`, que deixou de existir quando a listagem foi para o path.
- **Três versões para o PrismaClient do worker.** Uma dizia para chamar `createPrismaClient()`, outra para usar o `prisma` exportado, e o Tracker dizia uma terceira coisa. A leitura do código resolveu: importar `src/config/database.ts` já executa `createPrismaClient()`, e chamar de novo criaria um client ocioso. Alinhei FDD, ADR-002 e Tracker.
- **Tabela de status quebrada.** No FDD §6.2, uma linha da tabela ficou solta depois de um parágrafo.
- **Critério de aceite contraditório.** Um critério dizia que *todos* os erros começam com `WEBHOOK_`, mas o próprio FDD mostra que as validações Zod saem como `VALIDATION_ERROR`, porque `validate.middleware.ts` converte qualquer `ZodError`.
- **Linhas fracas no Tracker.** Dez linhas tinham uma fala que não sustentava o conteúdo. Foram reapontadas ou marcadas como proposta.
- **Cobertura do FDD.** Faltavam linhas para riscos, 5 códigos de erro e logs. O Tracker foi de 215 para 240 linhas.

**Achados da análise que a IA só levantou depois de ser empurrada a cruzar transcrição e código:**
- **Onde checar o limite de 64 KB.** Checar na inserção desfaria uma mudança de status válida, o que contraria [09:04] Bruno. Por isso, a checagem ficou no worker.
- **Ordem por pedido durante as retentativas** (RFC-Q-07).
- **`X-Timestamp` fora do HMAC**, o que o torna inútil contra replay (RFC-Q-08).
- **Criação do pedido.** `OrderService.create` grava o histórico `null → PENDING`, mas a integração combinada é só em `changeStatus` (RFC-Q-11).

**Resultado final validado por script:**
- 240 linhas no Tracker, com 81,7% vindas da transcrição e 44 do código;
- 0 citação inválida e 0 caminho inexistente sem marca;
- 0 link quebrado;
- 7 ADRs com todas as seções obrigatórias.

## Como navegar a entrega

| Ordem | Arquivo | O que contém |
| --- | --- | --- |
| 1 | [docs/PRD.md](docs/PRD.md) | Problema, público, objetivos com metas, escopo e fora de escopo, 15 requisitos funcionais, 12 não funcionais, riscos e critérios de aceitação |
| 2 | [docs/RFC.md](docs/RFC.md) | Proposta de arquitetura, 10 alternativas descartadas com trade-off, 12 questões em aberto e links para os ADRs |
| 3 | [docs/adrs/](docs/adrs/README.md) | 7 ADRs: [001 Outbox](docs/adrs/ADR-001-outbox-no-mysql.md), [002 Worker](docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md), [003 Retry/DLQ](docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md), [004 HMAC](docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md), [005 At-least-once](docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md), [006 Padrões](docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md), [007 Payload](docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md) |
| 4 | [docs/FDD.md](docs/FDD.md) | Modelo de dados, fluxos (outbox, worker, retry, DLQ, rotação), 8 contratos, matriz `WEBHOOK_*`, resiliência, observabilidade e integração com o código |
| 5 | [docs/TRACKER.md](docs/TRACKER.md) | 240 linhas ligando cada item a `[hh:mm] Nome` ou a um arquivo do código |
| – | [TRANSCRICAO.md](TRANSCRICAO.md) | Transcrição original da reunião (não alterada) |

**Leitura rápida.** Para quem tem pouco tempo, a sugestão é o TL;DR do RFC, depois a lista de ADRs e, por fim, a seção 10 do FDD ("Integração com o sistema existente").

O código da aplicação (`src/`, `prisma/`, `tests/` e configurações) **não foi alterado**. A entrega é só documental.
