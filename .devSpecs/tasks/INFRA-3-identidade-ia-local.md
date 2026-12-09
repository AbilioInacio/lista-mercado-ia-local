# INFRA-3 — Identidade `ia-local` para rodar em paralelo

| Campo | Valor |
| --- | --- |
| Fase | INFRA-3 |
| Status | ✅ Concluído |
| Responsável | Agente |
| Atualizado em | 2026-12-09 |
| Painel | [status.md](../status.md) |
| Depende de | INFRA-2 (projeto `lista-mercado` com containers, rede e volume próprios) |

## Objetivo

Dar ao clone uma identidade própria no Docker — prefixo **`lista-mercado-ia-local`** — para que ele rode **ao mesmo tempo** que o projeto original, sem compartilhar container, rede, volume ou porta.

## Decisões

- Prefixo `lista-mercado-ia-local` em projeto Compose, containers, imagem, rede e volume.
- Portas no host: app **3002** e Postgres **5435** (opção A aprovada). O projeto original segue em 3001/5434.
- Banco **novo e vazio**: schema pelas migrations no boot (`RUN_MIGRATIONS=true`) + `npm run db:seed:demo`.
- `POSTGRES_DB` mantém `mercado`: o banco vive dentro do container novo, sem conflito.
- `package.json`/`package-lock.json` **não** são renomeados nesta tarefa (o escopo pedido foi containers, rede e volumes); pode virar tarefa própria depois.
- Registro histórico não é reescrito: entradas antigas do `history.md`, arquivos INFRA-1/INFRA-2 e a linha M0-1 do `TAREFAS.md` continuam como estão.
- Sem dependências novas.

## Escopo

**Entra**

- `name: lista-mercado-ia-local`, `container_name` dos dois serviços, nome do volume e portas no `docker-compose.yml`.
- `.env.example` com as portas novas.
- Docs atuais (agentes, contexto, plano, handoff, tarefas) com os nomes e portas novos.
- Subir o projeto, rodar migrations + seed demo e validar.

**Não entra**

- Renomear `package.json`/`package-lock.json`.
- Migrar dados do volume original.
- Alterar o projeto original (`C:\Users\abili\Desktop\lista-mercado`) ou a pasta `teste opencode`.
- Commitar sem autorização explícita.

## Subtarefas

- [x] Registrar a tarefa e apontar no `status.md`
- [x] Renomear projeto, containers, volume e portas no `docker-compose.yml`
- [x] Atualizar `.env.example`
- [x] Atualizar `AGENTS.md`, `CONTEXT.md`, `PLANO.md` e `HANDOFF.md`
- [x] Atualizar `TAREFAS.md`, `tasks/CONTEXT.md` e `history.md`
- [x] Criar `.env` local e validar `docker compose config`
- [x] Subir, rodar migrations + seed demo e checar `/health` e login
- [x] Rodar `npm test` e registrar o log
- [x] Apresentar `git status`/`git diff --staged` e a mensagem de commit

## Arquivos afetados

| Arquivo | Mudança |
| --- | --- |
| `docker-compose.yml` | `name`, `container_name` (2), volume, portas 3002/5435 e `APP_URL` |
| `.env.example` | `APP_PORT`, `APP_URL` e `DATABASE_URL` nas portas novas |
| `AGENTS.md` | Seção 8: comandos e portas |
| `CONTEXT.md` | Árvore e tabela de ambiente |
| `PLANO.md` | Seção 10: como rodar |
| `HANDOFF.md` | Estado atual, tabela e seção “Como rodar” |
| `TAREFAS.md` | Linha INFRA-3 |
| `.devSpecs/status.md` | Tarefa atual e observações |
| `.devSpecs/history.md` | Entrada nova no topo |
| `.devSpecs/tasks/CONTEXT.md` | Item novo na tabela |
| `.devSpecs/tasks/INFRA-3-identidade-ia-local.md` | Este arquivo |

## Critérios de aceite

- `docker compose config` válido, projeto `lista-mercado-ia-local`.
- `docker compose ps` mostra `lista-mercado-ia-local` e `lista-mercado-ia-local-db` (healthy).
- `/health` responde `{"status":"ok","db":"ok"}` em `http://localhost:3002/health`.
- Seed demo disponível (`demo@lista.local` / `demo1234`) e `npm test` verde.
- Containers, rede e volume do projeto original intactos em 3001/5434.
- Sem vestígios do nome operacional antigo nas docs atuais (histórico preservado).

## Testes / validação

- `docker compose config` e `docker compose ps`.
- `curl http://localhost:3002/health` e `GET /login`.
- `npm run db:migrate` e `npm run db:seed:demo` (no container).
- `npm test`.
- `docker ps` antes/depois para confirmar que o projeto original não foi tocado.

## Riscos

| Risco | Mitigação |
| --- | --- |
| Colisão de portas com o projeto original | 3002/5435 conferidas livres antes de subir |
| Banco novo subir sem schema | `RUN_MIGRATIONS=true` no boot e migrations conferidas |
| `.env` ausente no clone | criar a partir do `.env.example` (não versionado) |
| Outro diretório (`teste opencode`) usa `name: lista-mercado` | prefixo novo isola este projeto; o outro segue intocado |
| Renomear volume e perder a referência ao banco antigo | volume original não é apagado nem renomeado |

## Log de progresso

| Data | O que foi feito | Validação |
| --- | --- | --- |
| 2026-12-09 | Plano aprovado (opção A, banco vazio com seed demo) | — |
| 2026-12-09 | `docker-compose.yml` com prefixo `lista-mercado-ia-local` e portas 3002/5435; `.env.example` atualizado | `docker compose config` válido: projeto `lista-mercado-ia-local`, `published: 3002/5435` |
| 2026-12-09 | Docs atualizados (`AGENTS.md` §8, `CONTEXT.md`, `PLANO.md`, `HANDOFF.md`, `TAREFAS.md`) e `.env` local criado a partir do exemplo | Varredura sem nomes operacionais antigos nas docs atuais |
| 2026-12-09 | Build, `up -d`, migrations no boot e seed demo | `docker compose ps` com app e banco healthy; 6 migrations; `/health` 200 (`db:ok`); `GET /login` 200; seed demo criado |
| 2026-12-09 | `npm test` e conferência do projeto original | 43/43 testes; `lista-mercado`/`lista-mercado-db` seguem rodando em 3001/5434 com `lista-mercado_pgdata` intacto |
