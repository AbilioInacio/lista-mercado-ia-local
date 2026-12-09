# CONTEXT — raiz do repositório

## Objetivo

App de lista de compras compartilhada por família (MVP web/PWA). Este arquivo é o mapa geral: estrutura, camadas e onde cada assunto mora. Este repositório é o clone `lista-mercado-ia-local`, que roda em paralelo ao projeto original (`lista-mercado`).

## Documentos de governança

| Arquivo | Papel |
| --- | --- |
| `README.md` | Capa do repositório: origem do clone, experimento acadêmico com modelo local e prints |
| `AGENTS.md` | Regras obrigatórias: plano antes de mudar, contexto, tarefas, handoff, commit por fase |
| `PLANO.md` | Produto, escopo, modelo de dados, rotas e fases |
| `TAREFAS.md` | Índice de fases, descrição e status |
| `HANDOFF.md` | Estado atual, decisões, pendências e próximo passo |
| `CONTEXT.md` | Este mapa (raiz) |
| `.devSpecs/CONTEXT.md` | Mapa da pasta de planejamento e suas regras |
| `.devSpecs/status.md` | Tarefa em andamento, progresso, bloqueios e próximo passo |
| `.devSpecs/history.md` | Histórico append-only de alterações, com problemas e soluções |
| `.devSpecs/tasks/*.md` | Detalhe de cada tarefa/fase (M8, M9...) |
| `.devSpecs/experimento/` | Protocolo e registro das execuções de avaliação de modelos locais |

## Árvore

```
/
├── README.md · AGENTS.md · PLANO.md · TAREFAS.md · HANDOFF.md · CONTEXT.md
├── .devSpecs/            # planejamento vivo: status, histórico e tarefas
│   ├── CONTEXT.md        # mapa da pasta de planejamento
│   ├── status.md         # tarefa em andamento + progresso
│   ├── history.md        # histórico append-only
│   ├── experimento/      # protocolo e registro das execuções de modelos locais
│   └── tasks/            # detalhe de cada fase (M8, M9...) + CONTEXT.md
├── docs/                 # decisões, ADRs e registro visual do M6
├── docker-compose.yml    # app + Postgres 16 (host: app 3002, db 5435; containers `lista-mercado-ia-local`/`lista-mercado-ia-local-db`)
├── Dockerfile            # node:22-alpine, non-root
├── .env.example          # variáveis de ambiente documentadas
├── .gitattributes        # normalização de fim de linha (LF)
├── package.json          # scripts start/dev/db:migrate/db:seed:demo/test
├── package-lock.json
├── skills/               # skills locais do projeto (M6)
├── tests/                # node:test (modelos + integração)
└── src/
    ├── app.js            # monta o Express e a ordem dos middlewares
    ├── server.js         # bootstrap (ping, migrations, listen, shutdown)
    ├── config/           # env.js
    ├── db/               # pool + migrations + seed de demonstração
    ├── models/           # entidades, validação e erros
    ├── repositories/     # SQL puro por entidade + relatórios
    ├── services/         # regras (auth, family, category, item, purchase, history, price)
    ├── routes/           # health, items, categories, purchases, history, auth, family
    ├── middleware/       # session, auth, flash, locals, csrf, rate-limit, error
    ├── views/            # partials, auth, family, items, categories, purchases, history, errors
    └── public/           # css, js e assets PWA
```

## Camadas

```
route (HTTP) → service (regra) → model (entidade + validação) → repository (SQL) → PostgreSQL
```

| Camada | Pode | Não pode |
| --- | --- | --- |
| `routes/` | ler `req`, renderizar | SQL, regra de negócio |
| `services/` | orquestrar regras | `req`/`res`, SQL direto |
| `models/` | validar, normalizar | banco, `req`/`res` |
| `repositories/` | SQL parametrizado | regra de negócio |
| `views/` | formatação de exibição | consultas, regra de negócio |

## Fluxo de uma requisição autenticada

1. `server.js` valida o banco, roda migrations e escuta a porta.
2. `app.js` aplica `helmet`, parser, estáticos e `/health` (fora da sessão).
3. `sessionMiddleware` carrega a sessão do Postgres; `loadUser` resolve `req.user`.
4. `flash`, `locals` e `csrf` preparam dados e protegem POSTs.
5. A rota chama um `service`.
6. O `service` aplica a regra, usa `model` para validar e `repository` para persistir.
7. A rota renderiza EJS ou redireciona com flash.

## Ambiente local

| Serviço | Endereço | Container |
| --- | --- | --- |
| App | http://localhost:3002 | `lista-mercado-ia-local` |
| Health | http://localhost:3002/health | `lista-mercado-ia-local` |
| Postgres (host) | localhost:5435 (`app`/`app`, banco `mercado`) | `lista-mercado-ia-local-db` |

- Os nomes fixos vêm de `container_name` no `docker-compose.yml` e do `name: lista-mercado-ia-local`; imagem, rede e volume também usam o prefixo `lista-mercado-ia-local*` (`lista-mercado-ia-local-app`, `lista-mercado-ia-local_default`, `lista-mercado-ia-local_pgdata`).
- `docker compose ps` lista `lista-mercado-ia-local` e `lista-mercado-ia-local-db`; comandos por serviço (`docker compose exec app …`) seguem iguais.
- Este clone roda **em paralelo** ao projeto original (`lista-mercado`, portas 3001/5434), sem compartilhar containers, rede ou volume.

## Convenções rápidas

- Tudo que é da família filtra por `family_id` do usuário logado.
- Dinheiro nunca em `float`; banco usa `numeric(10,2)`.
- Quantidade nunca em `float`; banco usa `numeric(10,3)` e a aplicação trata como string decimal.
- SQL só em `repositories/`, sempre parametrizado.
- Interface e documentação em PT-BR; moeda BRL.
- Lista principal em `/`, agrupada por categoria e prioridade; categorias em `/categorias`.
- Carrinho em `/carrinho` (uma compra aberta por família); `/compras/nova` e `/compras/:id` redirecionam para ele.
- No carrinho o preço é unitário e o total da linha é calculado; finalizar dá baixa só nos itens “No carrinho”.
- Calculadora A × B em `/comparar` (pré-preenchida por item/carrinho): cálculo 100% no navegador, sem POST nem persistência, com base massa/volume/comprimento/contagem.
- Produto é `items.name`/`product_name` (nome-base); marca e embalagem (`2 × 800 g`) são campos separados. Preços manuais ficam em `price_observations` e o histórico unificado em `item_price_history`; mercados em `stores`.
- A página de preços mostra “Comparar marcas e mercados” com variantes do mesmo produto agrupadas por base (kg/L/m/un), filtros de marca/mercado/tipo/período e melhor oferta por seção.
- Skills de apoio ficam em `skills/` (locais do projeto), nunca em configuração global.
- Todo planejamento aprovado vira um arquivo em `.devSpecs/tasks/` antes da implementação; `TAREFAS.md` apenas indexa.
- A tarefa em andamento e o progresso ficam em `.devSpecs/status.md`; o detalhe, em `.devSpecs/tasks/`.
- O histórico de alterações fica em `.devSpecs/history.md` (append-only).
- Toda pasta versionada tem `CONTEXT.md` (exceto `.git/` e `node_modules/`); toda alteração exige atualizar o da pasta e criar o que faltar.
- Ao concluir cada fase, um commit (regra 9 do `AGENTS.md`).

## Depende de / é usado por

- Nada acima na hierarquia. É o ponto de entrada da documentação.
