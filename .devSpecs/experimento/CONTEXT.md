# CONTEXT — .devSpecs/experimento/

## Objetivo

Guardar o protocolo e o registro das execuções que avaliam modelos pequenos locais neste
repositório.

## O que cada arquivo faz

| Arquivo | Papel |
| --- | --- |
| `CONTEXT.md` | Este arquivo |
| `protocolo.md` | Regras de execução, métricas e comparação |
| `runs.md` | Registro append-only, uma entrada por execução |

## Regras

- `runs.md` é append-only; execuções não são reescritas.
- Cada execução parte de `baseline-m14` e vive numa branch `run/*`.
- A avaliação não altera o código de produção; os resultados ficam nas branches de execução.

## Depende de / é usado por

- Depende de `AGENTS.md` (§5, §9 e §10) e de `.devSpecs/tasks/`.
- Usado para comparar modelos entre si e acompanhar trocas de modelo.
