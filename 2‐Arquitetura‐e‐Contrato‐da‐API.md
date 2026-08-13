# Arquitetura e Contrato da API

## Identificação

- Nome: QA Review AI API
- Versão exibida no Swagger: 1.0.0
- Especificação: OpenAPI 3.0
- Base local observada: http://localhost:3000
- Prefixo da API: /api
- Documentação Swagger: http://localhost:3000/api/docs

## Descrição

A QA Review AI API é uma API REST para revisão, padronização e classificação de relatos de bugs.

A aplicação disponibiliza recursos de autenticação, usuários, análises de bugs, critérios de severidade, health check e documentação Swagger.

## Endpoints confirmados

### Autenticação

- `POST /api/auth/login` — autenticar um usuário.

### Usuários

- `POST /api/users` — cadastrar usuário.
- `GET /api/users` — consultar todos os usuários.

### Análises de bugs

- `POST /api/bug-reviews` — criar análise de bug.
- `GET /api/bug-reviews` — consultar análises de bug.
- `GET /api/bug-reviews/{id}` — consultar análise por ID.

### Severidades

- `GET /api/severities` — consultar severidades.
- `POST /api/severities` — cadastrar severidade.
- `PUT /api/severities/{id}` — editar severidade.

### Infraestrutura e documentação

- `GET /api/health` — health check.
- `GET /api/docs` — Swagger UI.

## Autenticação

A autenticação é realizada pelo endpoint:

`POST /api/auth/login`

O corpo da requisição utiliza JSON com os campos:

- `email`;
- `password`.

A resposta de sucesso observada utiliza HTTP 200 e contém:

- `token`;
- `user.id`;
- `user.name`;
- `user.email`;
- `user.role`.

As demais rotas protegidas utilizam o token JWT obtido no login.

## Exemplo de requisição de login

    {
      "email": "usuario@example.com",
      "password": "senha-configurada-localmente"
    }

## Exemplo de estrutura de resposta

    {
      "token": "<token-jwt>",
      "user": {
        "id": "<id-do-usuario>",
        "name": "<nome-do-usuario>",
        "email": "<email-do-usuario>",
        "role": "<perfil-do-usuario>"
      }
    }

Tokens e senhas reais não devem ser publicados na documentação.

## Consulta de usuários

O endpoint `GET /api/users` utiliza paginação.

A requisição observada utilizou:

- `page=1`;
- `limit=10`.

A resposta observada possui:

- `page`;
- `limit`;
- `total`;
- `items`.

Cada item retornado possui informações de usuário, como:

- `id`;
- `name`;
- `email`;
- `role`;
- `createdAt`;
- `updatedAt`.

Foi identificado um defeito porque a resposta também retornou `passwordHash`. Esse comportamento está documentado na página [[7-Reporte-de-Defeitos]](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/7%E2%80%90Reporte%E2%80%90de%E2%80%90Defeitos).

## Schemas observados no Swagger

A documentação Swagger apresenta os seguintes schemas:

- `LoginRequest`;
- `AuthResponse`;
- `CreateUserRequest`;
- `BugReviewRequest`;
- `BugReviewResponse`;
- `SeverityCriterionRequest`;
- `UserSummary`.

## Perfis observados

A resposta de autenticação utiliza o campo `user.role`.

Durante a validação manual foi observado o perfil:

`admin`

A existência, as permissões e o comportamento dos demais perfis devem ser confirmados durante os testes dos endpoints protegidos.

## Respostas HTTP observadas

No login, foram observados:

- HTTP 200 — login realizado com sucesso;
- HTTP 401 — credenciais inválidas.

Os códigos de resposta dos demais endpoints devem ser registrados após sua execução no Swagger.

## Health check

O endpoint confirmado é:

`GET /api/health`

Ele deve ser utilizado para verificar se a aplicação está disponível.

## Swagger

A documentação da API está disponível em:

`http://localhost:3000/api/docs`

O Swagger deve ser utilizado para confirmar:

- rotas;
- parâmetros;
- payloads;
- autenticação;
- códigos de resposta;
- schemas;
- exemplos.

## Arquitetura lógica

    Cliente
       |
       v
    API Express
       |
       +--> Autenticação
       |
       +--> Usuários
       |
       +--> Análises de bugs
       |
       +--> Severidades
       |
       +--> Health check
       |
       v
    Respostas JSON

## Fonte da verdade

O contrato técnico desta página deve ser mantido de acordo com:

- implementação real da API;
- documentação Swagger;
- respostas observadas durante os testes;
- casos de teste executados.

Quando houver diferença entre um exemplo antigo e o Swagger atual, o Swagger e a resposta real devem prevalecer.