# Reporte de Defeitos

## BUG-001 — Endpoint de usuários expõe `passwordHash`

### Status

Aberto

### Severidade

S2 — Alta

### Endpoint

`GET /api/users`

### Código HTTP observado

`200 OK`

### Descrição

O endpoint de consulta de usuários retorna o campo `passwordHash` na resposta HTTP.

Mesmo sendo um valor criptografado, esse campo é uma informação sensível e não deveria ser exposto ao cliente da API.

### Pré-condições

- API em execução;
- usuário autenticado;
- token com permissão administrativa;
- acesso ao endpoint de usuários.

### Passos para reproduzir

1. Autenticar um usuário administrador.
2. Autorizar o Swagger com o token recebido.
3. Executar `GET /api/users`.
4. Verificar os campos retornados em `items`.

### Resultado atual

A resposta inclui informações de usuários e também o campo sensível `passwordHash`.

### Resultado esperado

A resposta deve retornar somente os campos necessários para consulta, como:

- `id`;
- `name`;
- `email`;
- `role`;
- `createdAt`;
- `updatedAt`.

O campo `passwordHash` não deve ser retornado.

### Impacto

A exposição aumenta o risco de vazamento de informações relacionadas às credenciais dos usuários.

### Evidência

A evidência foi obtida durante a execução manual do endpoint no Swagger UI.

Dados sensíveis foram omitidos desta documentação.

### Requisitos relacionados

- RF-003 — Autorização por perfil;
- RF-004 — Gerenciamento de usuários.

### Observação

Este defeito permanece aberto para fins de documentação e acompanhamento de qualidade.