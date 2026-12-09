# 🛒 Lista de Mercado — IA Local

![Experimento acadêmico](https://img.shields.io/badge/experimento-acad%C3%AAmico-B84A1F)
![Modelo qwen3.5-4b](https://img.shields.io/badge/modelo-qwen3.5--4b-6B4FBB)
![Node.js 22](https://img.shields.io/badge/Node.js-22-339933?logo=node.js&logoColor=white)
![PostgreSQL 16](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

Clone do projeto [Lista de Mercado](https://github.com/AbilioInacio/lista-mercado), usado
como base para um **experimento acadêmico**: testar e avaliar o desempenho de **modelos
pequenos rodando em máquinas locais** em uma aplicação real, com regras de negócio e banco
de dados de verdade.

**Modelo avaliado:** `qwen3.5-4b`

> **Aviso:** este é um repositório de estudo. **Não** é o projeto oficial.

| Lista — tema claro | Lista — tema escuro (menu aberto) |
|:---:|:---:|
| ![Lista no tema claro](docs/m6/home-light.jpeg) | ![Lista no tema escuro com o menu aberto](docs/m6/home-dark.jpeg) |

## O experimento

- **Objetivo:** medir desempenho, qualidade das entregas e limites do `qwen3.5-4b` em
  execução local, sem depender de APIs na nuvem.
- **Bancada:** este app, usado como fonte de tarefas reais (features, correções, testes e
  documentação) em vez de exercícios isolados.
- **Modelo:** modelos pequenos rodando na própria máquina, avaliados por resultado
  funcional, testes e consistência com as regras do projeto.

## Sobre o app

Lista de compras compartilhada por família (web/PWA): Node.js + Express + EJS +
PostgreSQL + Docker, SQL puro e renderização no servidor.

| Compra — tema escuro | Preços — tema claro |
|:---:|:---:|
| ![Checklist da compra no tema escuro](docs/m6/compra-dark.jpeg) | ![Histórico de preços no tema claro](docs/m6/precos-light.jpeg) |

## Origem deste repositório

- Repositório de origem: <https://github.com/AbilioInacio/lista-mercado>
- Commit usado no clone: `cc2bbbd91b079ca9af40d517781cdaf012bac26e`
  (`cc2bbbd`, branch `main`, 2026-12-09)
- Sem vínculo com o histórico original: o repositório foi reiniciado com um commit
  inicial e o remote `origin` aponta apenas para cá.

## Como rodar

```bash
docker compose up --build -d
```

- App: <http://localhost:3002>
- Banco: `localhost:5435` (`app` / `app`, base `mercado`)
- Seed demo: `docker compose exec app npm run db:seed:demo`
  (login `demo@lista.local` / `demo1234`)

## Documentação

- [HANDOFF](HANDOFF.md) — estado atual do projeto
- [Plano](PLANO.md) — produto, escopo e modelo de dados
- [Tarefas](TAREFAS.md) — índice de fases
- [Regras](AGENTS.md) — regras de trabalho do repositório
- [Registro visual do redesign](docs/m6/README.md) — decisões e screenshots do M6
