# INFRA-4 — Protocolo de avaliação de modelos locais

| Campo | Valor |
| --- | --- |
| Fase | INFRA-4 |
| Status | ✅ Concluído |
| Responsável | Agente |
| Atualizado em | 2026-12-09 |
| Painel | [status.md](../status.md) |
| Depende de | INFRA-3 (ambiente `ia-local`) e GOV-1..GOV-4 |

## Objetivo

Definir como avaliar modelos pequenos rodando localmente neste repositório: ponto de
partida fixo, prompt padrão, métricas comparáveis e registro append-only das execuções.

## Decisões

- Baseline imutável via tag anotada `baseline-m14` no commit `1e2bd3c`.
- Uma execução por subtarefa, numa branch `run/<modelo>-<tarefa>`; a `main` não recebe
  commit de execução.
- Métricas: testes, critérios de aceite, defeitos, aderência às regras, intervenções
  humanas e duração.
- Registro em `.devSpecs/experimento/runs.md`, append-only.
- Exceção de branch registrada no `AGENTS.md` §9.
- Sem dependências novas e sem alteração de código de aplicação.

## Escopo

**Entra**

- `protocolo.md`, `runs.md` e `CONTEXT.md` em `.devSpecs/experimento/`.
- Tag `baseline-m14`.
- Exceção de branch no `AGENTS.md` §9 e atualização dos mapas (`CONTEXT.md`).

**Não entra**

- Executar a primeira avaliação (isso é a M14-1, feita depois).
- Alterar README, código, schema, compose ou `.env`.
- Push da tag.

## Subtarefas

- [x] Registrar a tarefa e apontar no `status.md`
- [x] Criar `protocolo.md`, `runs.md` e `CONTEXT.md`
- [x] Registrar a exceção de branch no `AGENTS.md` §9
- [x] Atualizar `CONTEXT.md` (raiz) e `.devSpecs/CONTEXT.md`
- [x] Criar a tag `baseline-m14` em `1e2bd3c`
- [x] Atualizar `TAREFAS.md` e `history.md`
- [x] Apresentar `git status`/`git diff --staged` e a mensagem de commit

## Arquivos afetados

| Arquivo | Mudança |
| --- | --- |
| `.devSpecs/experimento/protocolo.md` | Protocolo (novo) |
| `.devSpecs/experimento/runs.md` | Registro (novo) |
| `.devSpecs/experimento/CONTEXT.md` | Contexto da pasta (novo) |
| `AGENTS.md` | §9: branch `run/*` como exceção |
| `CONTEXT.md` | Árvore e governança com `experimento/` |
| `.devSpecs/CONTEXT.md` | Linha `experimento/` na tabela |
| `.devSpecs/status.md` | Tarefa atual → INFRA-4 e retorno à M14 |
| `TAREFAS.md` | Linha INFRA-4 |
| `.devSpecs/history.md` | Entrada INFRA-4 |
| `.devSpecs/tasks/INFRA-4-protocolo-de-avaliacao.md` | Este arquivo |

## Critérios de aceite

- `protocolo.md` descreve baseline, prompt, métricas, sucesso e isolamento.
- `runs.md` tem template e tabela-resumo, sem execuções registradas.
- Tag anotada `baseline-m14` existe e aponta `1e2bd3c`.
- `AGENTS.md` §9 cita a branch `run/*` sem contradizer a regra da `main`.
- Nenhum arquivo de aplicação alterado.

## Testes / validação

- `git tag -n` / `git show baseline-m14 --stat`.
- `git status` limpo antes da tag e depois do commit.
- Links relativos entre `protocolo.md`, `runs.md` e `CONTEXT.md`.

## Riscos

| Risco | Mitigação |
| --- | --- |
| Execução sujar a `main` | branch `run/*` obrigatória, partindo da tag |
| Baseline mudar depois | tag anotada e imutável no commit `1e2bd3c` |
| Registro virar rascunho | `runs.md` append-only, com os campos do template |
| Comparação injusta entre modelos | mesma tarefa, mesmo baseline e mesmo prompt |

## Log de progresso

| Data | O que foi feito | Validação |
| --- | --- | --- |
| 2026-12-09 | Plano aprovado | — |
| 2026-12-09 | Protocolo, registro, contexto e tarefa criados; `AGENTS.md` e mapas atualizados | Links relativos conferidos |
| 2026-12-09 | Tag `baseline-m14` criada em `1e2bd3c` | `git tag -n` |
