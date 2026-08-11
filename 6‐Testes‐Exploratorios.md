# Testes Exploratórios

## Objetivo

Explorar comportamentos da QA Review AI API que não estão totalmente cobertos pelos casos de teste planejados.

Os testes exploratórios serão executados manualmente no Swagger e registrados somente quando houver evidência.

## Regras da sessão

Cada sessão deve registrar:

- data;
- ambiente;
- endpoint;
- dados utilizados;
- comportamento observado;
- dúvidas;
- defeitos encontrados;
- evidência sanitizada.

Não registrar:

- senhas;
- tokens;
- passwordHash;
- chaves de API;
- dados pessoais desnecessários.

## CH-001 — Autenticação e autorização

### Missão

Verificar se as rotas protegidas rejeitam acessos sem autenticação ou com autenticação inválida.

### Alvos

- `POST /api/auth/login`;
- `POST /api/users`;
- `GET /api/users`;
- `POST /api/bug-reviews`;
- `GET /api/bug-reviews`;
- `GET /api/severities`.

### Explorações

- executar rota protegida sem token;
- utilizar token inválido;
- utilizar token expirado;
- comparar permissões de diferentes perfis;
- verificar o código HTTP retornado;
- verificar se a mensagem de erro não expõe informações internas.

### Resultado

Pendente de execução completa.

## CH-002 — Paginação de usuários

### Missão

Explorar os limites da consulta paginada de usuários.

### Endpoint

`GET /api/users`

### Explorações

- `page=1` e `limit=10`;
- página inexistente;
- página igual a zero;
- limite igual a zero;
- limite negativo;
- limite muito alto;
- parâmetros ausentes;
- parâmetros com texto.

### Verificar

- código HTTP;
- quantidade de itens;
- valor de `total`;
- comportamento de página vazia;
- ausência de dados sensíveis;
- presença indevida de `passwordHash`.

### Resultado

A consulta com `page=1` e `limit=10` foi executada.

Foi identificado o defeito BUG-001 relacionado à exposição de `passwordHash`.

Os demais cenários estão pendentes.

## CH-003 — Análise de relatos de bugs

### Missão

Explorar a criação e a consulta de análises de bugs.

### Alvos

- `POST /api/bug-reviews`;
- `GET /api/bug-reviews`;
- `GET /api/bug-reviews/{id}`.

### Explorações

- relato completo;
- relato sem título;
- relato sem descrição;
- corpo vazio;
- campos com tipos incorretos;
- identificador existente;
- identificador inexistente;
- texto muito curto;
- texto muito longo;
- relato ambíguo;
- relato com informações contraditórias.

### Verificar

- validação dos campos;
- código HTTP;
- estrutura da resposta;
- severidade retornada;
- informações ausentes;
- resultado esperado;
- tratamento de erros.

### Resultado

Pendente de execução.

## CH-004 — Critérios de severidade

### Missão

Explorar consulta, cadastro e alteração dos critérios de severidade.

### Alvos

- `GET /api/severities`;
- `POST /api/severities`;
- `PUT /api/severities/{id}`.

### Explorações

- consultar lista existente;
- cadastrar critério válido;
- cadastrar critério incompleto;
- cadastrar critério duplicado;
- alterar critério existente;
- alterar critério inexistente;
- utilizar identificador inválido;
- enviar campos com tipos incorretos.

### Verificar

- regras de validação;
- duplicidade;
- códigos HTTP;
- mensagens de erro;
- consistência dos dados retornados.

### Resultado

Pendente de execução.

## CH-005 — Segurança das respostas

### Missão

Verificar se os endpoints retornam somente as informações necessárias.

### Alvos

Todos os endpoints autenticados, principalmente:

- `GET /api/users`;
- `POST /api/auth/login`;
- `POST /api/bug-reviews`;
- `GET /api/bug-reviews`.

### Verificar

- presença de senha;
- presença de `passwordHash`;
- presença de token em respostas que não sejam de login;
- stack trace;
- dados internos;
- chaves de integração;
- informações de outros usuários sem permissão.

### Resultado

O endpoint `GET /api/users` apresentou exposição de `passwordHash`.

O defeito foi registrado como BUG-001 na página [[7-Reporte-de-Defeitos]].

## Modelo de registro

### Sessão

- ID:
- Data:
- Endpoint:
- Objetivo:
- Dados utilizados:
- Resultado observado:
- Resultado esperado:
- Evidência:
- Defeito relacionado:
- Próximo passo:

## Situação atual

Os charters foram definidos, mas ainda não foram executados integralmente.

Somente os resultados explicitamente registrados como observados devem ser considerados evidência real.