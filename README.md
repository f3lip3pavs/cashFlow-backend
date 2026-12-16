# Cash Flow — Back-end

API de uma aplicação de controle de fluxo de caixa, desenvolvida como projeto de estudo. É o par do front-end em React: https://github.com/f3lip3pavs/cashFlow-frontend

## Tecnologias

- Node.js e Express
- MongoDB com Mongoose
- Autenticação com JSON Web Token (JWT)
- Variáveis de ambiente com dotenv

## Estrutura do projeto

- `routes/` — definição das rotas da API
- `controller/` — recebimento das requisições e respostas
- `service/` — regras de negócio
- `model/` — modelos de dados do Mongoose
- `middleware/` — middlewares, incluindo autenticação
- `config/` — configurações da aplicação

## Como rodar localmente

1. Clone o repositório e instale as dependências com `npm install`.
2. Crie um arquivo `.env` na raiz com as variáveis usadas em `config/` (conexão com o MongoDB e segredo do JWT).
3. Inicie o servidor em modo de desenvolvimento com `npm run dev`.

## Sobre

Projeto pessoal de estudo, feito para praticar a construção de uma API REST completa, do banco de dados à autenticação, consumida por um front-end separado.
