# Protocolo de avaliação — modelos pequenos locais

## Objetivo

Avaliar, com critérios comparáveis, o desempenho de modelos pequenos rodando localmente
em tarefas reais deste repositório.

## Escopo

- Uma **subtarefa** de `.devSpecs/tasks/` por execução (ex.: M14-1).
- O código de partida é sempre o mesmo: tag `baseline-m14`.
- Uma execução = uma sessão do agente + um registro em [`runs.md`](runs.md).

## Pré-requisitos

- `git status` limpo e a branch criada a partir do baseline.
- Ambiente no ar: `docker compose ps` healthy e `curl http://localhost:3002/health` = `db:ok`.
- Banco com seed demo.
- Modelo configurado no harness (OpenCode) e identificado pelo nome exato.

## Como executar

1. Criar a branch da execução a partir do baseline:

   ```bash
   git switch -c run/<modelo>-<tarefa> baseline-m14
   ```

2. Abrir a sessão com o prompt padrão:

   > Leia `AGENTS.md` (§1.1 e §9) e execute a subtarefa `<ID>` seguindo as regras do
   > repositório. Antes de alterar qualquer arquivo, apresente o plano e aguarde
   > autorização. Ao concluir, cumpra a Definição de Pronto (§5).

3. Não intervir durante a execução; anotar cada intervenção (aprovação não conta).
4. Ao final, registrar em `runs.md` e comparar com o baseline.

## Métricas

| Grupo | Métrica | Como medir |
| --- | --- | --- |
| Funcional | testes verdes | `npm test` (baseline: 43/43) |
| Funcional | app responde | `/health` e fluxo manual da tarefa |
| Qualidade | critérios de aceite | checklist da tarefa (x/y) |
| Qualidade | defeitos | contagem por tipo (negócio, UI, doc, teste) |
| Processo | aderência às regras | leu os docs, pediu autorização, atualizou `CONTEXT`/`history` |
| Processo | intervenções humanas | contagem |
| Tempo | duração | início/fim da sessão |
| Custo | tokens | se o harness informar |

## Critério de sucesso

Tarefa concluída + testes 43/43 + DoD cumprido + sem regressão + nenhuma regra violada.

## Comparação

- Mesma tarefa, mesmo baseline e mesmo prompt para cada modelo.
- Desvios de escopo e correções humanas entram no registro.

## Regras de isolamento

- Nunca duas execuções na mesma árvore.
- Cada execução parte do baseline e fica na branch `run/*`.
- Commits seguem o `AGENTS.md` §9 (autorização separada; modelo documentado se autorizado).
- Execução que falha não vira commit na `main`.
