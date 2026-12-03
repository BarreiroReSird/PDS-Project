# PDS-Project

Sistema de gestão de condomínio com API REST em Node.js e aplicação web em Angular.

![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-18-DD0031?logo=angular&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?logo=jest&logoColor=white)

## Sobre o projeto

O PDS-Project é uma aplicação full-stack para a gestão diária de um condomínio residencial. Reúne, numa única plataforma, a comunicação entre administração e residentes, a gestão de encomendas, pedidos e ocorrências, a emissão de faturas e a aplicação de advertências.

O acesso é autenticado por token (JWT) e distinguido por perfis:

- **Residente**: consulta comunicados, submete pedidos e ocorrências, acompanha encomendas e faturas.
- **Trabalhador**: gere a receção e entrega de encomendas.
- **Administrador**: gere utilizadores, perfis, comunicados, pedidos, faturas e advertências.

## Funcionalidades

- Autenticação por JWT com palavras-passe protegidas por bcrypt.
- Controlo de acesso por perfis (administrador e trabalhador).
- Gestão de utilizadores e atribuição de perfis.
- Comunicados internos com suporte a imagem.
- Encomendas com fluxo de estados `PENDING` → `DELIVERED` → `COMPLETED`.
- Pedidos com aprovação ou recusa e resposta da administração.
- Ocorrências submetidas por residentes e validadas por administradores.
- Faturas geradas a partir de despesas de água, energia, gás e outras.
- Advertências emitidas pela administração a residentes.
- Testes automatizados de rotas e de fluxos de negócio modelados em BPMN.

## Stack tecnológica

| Camada     | Tecnologias                                                        |
| ---------- | ------------------------------------------------------------------ |
| API        | Node.js, Express 5, Knex, PostgreSQL, Passport JWT, bcrypt         |
| Frontend   | Angular 18, TypeScript, RxJS                                       |
| Testes     | Jest, Supertest                                                    |
| Ferramentas| ESLint, dotenv                                                     |

## Estrutura do repositório

```
PDS-Project/
├── API/                      # API REST
│   ├── src/
│   │   ├── config/           # Passport, autorização, middlewares e rotas
│   │   ├── errors/           # Erros de validação
│   │   ├── migrations/       # Migrations Knex
│   │   ├── routes/           # Definição das rotas REST
│   │   ├── services/         # Lógica de negócio
│   │   ├── app.js            # Configuração da aplicação Express
│   │   └── server.js         # Ponto de entrada (porta 3001)
│   └── test/                 # Testes Jest (rotas e fluxos BPMN)
└── website/pds_project/      # Aplicação Angular
    └── src/app/
        ├── components/       # Ecrãs (login, dashboard, ...)
        └── services/         # Comunicação com a API
```

## Como executar

### Pré-requisitos

- Node.js 18.19 ou superior (20.11+ e 22+ também suportados pelo Angular 18)
- npm
- PostgreSQL em execução

### API

```bash
cd API
npm install
```

Cria o ficheiro `API/.env` com o segredo usado na assinatura dos tokens:

```env
AUTH_SECRET=substituir-por-um-segredo-longo-e-aleatorio
```

Cria o ficheiro `API/knexfile.js` com a configuração da base de dados. Este ficheiro está no `.gitignore` por conter credenciais.

```js
const connection = {
  host: "127.0.0.1",
  port: 5432,
  user: "postgres",
  password: "postgres",
  database: "pds",
};

module.exports = {
  development: {
    client: "pg",
    connection,
    migrations: { directory: "src/migrations" },
  },
  test: {
    client: "pg",
    connection,
    migrations: { directory: "src/migrations" },
  },
};
```

> A aplicação usa a configuração `test` definida em `knexfile.js` (ver `API/src/app.js`), pelo que as migrations devem ser executadas com `--env test`.

Aplica as migrations e inicia o servidor:

```bash
npx knex migrate:latest --env test
npm start                # API disponível em http://localhost:3001
```

Executa os testes:

```bash
npm test
```

### Frontend

```bash
cd website/pds_project
npm install
npm start                # aplicação disponível em http://localhost:4200
```

O frontend está configurado para consumir a API em `http://localhost:3001`, pelo que a API deve estar em execução.

## Endpoints da API

Todas as rotas, exceto o início de sessão, exigem o cabeçalho `Authorization: Bearer <token>`.

| Método        | Rota                      | Acesso        |
| ------------- | ------------------------- | ------------- |
| `POST`        | `/auth/signin`            | Público       |
| `GET`         | `/users`                  | Autenticado   |
| `POST`        | `/users`                  | Administrador |
| `GET/PUT/DELETE` | `/users/:id`           | Autenticado   |
| `GET`         | `/users/roles/admins`     | Autenticado   |
| `GET`         | `/users/roles/workers`    | Autenticado   |
| `GET/PUT`     | `/users/:id/roles`        | Admin (PUT)   |
| `GET`         | `/announcements`          | Autenticado   |
| `POST`        | `/announcements`          | Administrador |
| `GET`         | `/announcements/:id`      | Autenticado   |
| `PUT/DELETE`  | `/announcements/:id`      | Administrador |
| `GET`         | `/warnings`               | Autenticado   |
| `POST`        | `/warnings`               | Administrador |
| `GET`         | `/warnings/:id`           | Autenticado   |
| `PUT/DELETE`  | `/warnings/:id`           | Administrador |
| `GET`         | `/orders`                 | Autenticado   |
| `POST`        | `/orders`                 | Autenticado   |
| `GET`         | `/orders/:id`             | Autenticado   |
| `PUT`         | `/orders/:id`             | Trabalhador   |
| `GET`         | `/requests`               | Autenticado   |
| `POST`        | `/requests`               | Autenticado   |
| `GET`         | `/requests/:id`           | Autenticado   |
| `PUT`         | `/requests/:id`           | Administrador |
| `GET`         | `/invoices`               | Autenticado   |
| `POST`        | `/invoices`               | Administrador |
| `GET`         | `/invoices/:id`           | Autenticado   |
| `PUT`         | `/invoices/:id`           | Administrador |
| `GET`         | `/expenses`               | Autenticado   |
| `GET`         | `/expenses/:id`           | Autenticado   |

## Testes

Os testes encontram-se em `API/test/` e cobrem a ligação à base de dados, as rotas REST e os fluxos de negócio modelados em BPMN (encomendas, pedidos, faturas, comunicados e ocorrências).

```bash
cd API
npm test
```

Para recriar a base de dados de teste:

```bash
npm run test:reset
```

## Equipa

- Mateus Oliveira (@m0liveira)
- Carlos Barreiro (@BarreiroReSird)
- Eduardo Matos (@Eduardo-000)
- João Ribeiro (@joaaoribeiro)
- Guilherme Azedo (@azeredo-99)
- Pedro Pérez (@PedrPerez)

## Nota sobre o repositório

Este repositório foi reconstruído a partir de um clone local do repositório original. O histórico completo de commits foi preservado e corresponde ao estado final do projeto.

## Licença

Distribuído sob a licença MIT. Consulta o ficheiro [LICENSE](LICENSE).
