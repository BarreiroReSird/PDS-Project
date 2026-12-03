# PDS-Project

## Nota sobre este repositório

O repositório original deste projeto no GitHub foi **apagado**. Este repositório foi recuperado a partir de um clone local que ainda existia no computador de um dos membros do grupo.

Tivemos a sorte de esse clone ainda conter o **histórico completo de commits** (57 commits, desde o commit inicial até à versão final do projeto), pelo que todo o histórico de desenvolvimento foi reintegrado aqui — não se trata apenas de um snapshot do código final. O conteúdo corresponde ao estado final do projeto tal como estava no repositório do grupo.

> Se existir um fork, mirror ou outra cópia do repositório original, agradece-se que seja partilhado para cruzar eventuais diferenças.

## O projeto

Projeto desenvolvido no âmbito de um módulo da universidade, em grupo de 6 elementos. É um sistema de gestão full-stack composto por:

- **`API/`** — REST API em **Node.js** com **Express 5**, **Knex** e **PostgreSQL**. Inclui autenticação JWT (Passport), palavras-passe com bcrypt, controlo de acesso por perfis (admin/worker), e os módulos de utilizadores, papéis, avisos, advertências, encomendas, pedidos, faturas, despesas e relatórios (PDF via pdfkit, e-mail via nodemailer). Inclui testes com **Jest + Supertest**, incluindo testes de fluxos de negócio modelados em BPMN.
- **`website/pds_project/`** — Frontend em **Angular 18** que consome a API (componentes de login, dashboard, avisos, encomendas, pedidos, faturas, advertências e relatórios).

## Estrutura

```
PDS-Project/
├── API/                      # REST API (Node.js + Express + Knex + PostgreSQL)
│   ├── src/
│   │   ├── config/           # Passport, middlewares, autorização, rotas
│   │   ├── migrations/       # Migrations Knex
│   │   ├── routes/           # Rotas REST (users, orders, invoices, ...)
│   │   ├── services/         # Lógica de negócio
│   │   └── server.js         # Entry point (porta 3001)
│   └── test/                 # Testes Jest (rotas + fluxos BPMN)
└── website/pds_project/      # Frontend Angular 18
    └── src/app/              # Componentes e serviços
```

## Como executar

### API

```bash
cd API
npm install
```

É necessário configurar a ligação à base de dados PostgreSQL:

- Criar `API/knexfile.js` (está no `.gitignore` por conter credenciais) com as configurações de ligação.
- Definir as variáveis de ambiente num ficheiro `.env` (ex.: segredo JWT, credenciais de e-mail).

```bash
npx knex migrate:latest   # correr migrations
npm start                # API em http://localhost:3001
npm test                 # testes Jest
```

### Website

```bash
cd website/pds_project
npm install
ng serve                 # http://localhost:4200
```

## Equipa

- Mateus Oliveira (@m0liveira)
- Carlos Barreiro (@BarreiroReSird)
- Eduardo Matos (@Eduardo-000)
- João Ribeiro (@joaaoribeiro)
- Guilherme Azedo (@azeredo-99)
- Pedro Pérez (@PedrPerez)

## Licença

Ver ficheiro [LICENSE](LICENSE).
