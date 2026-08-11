# Plano de Teste

## Objetivo

Definir a sequência de validação da QA Review AI API, utilizando o Swagger, a execução manual dos endpoints e as evidências reais obtidas durante os testes.

## Escopo desta rodada

Serão validados os seguintes endpoints:

- `POST /api/auth/login`;
- `POST /api/users`;
- `GET /api/users`;
- `POST /api/bug-reviews`;
- `GET /api/bug-reviews`;
- `GET /api/bug-reviews/{id}`;
- `GET /api/severities`;
- `POST /api/severities`;
- `PUT /api/severities/{id}`;
- `GET /api/health`;
- `GET /api/docs`.

## Ambiente

- aplicação executada localmente;
- endereço base observado: `http://localhost:3000`;
- prefixo da API: `/api`;
- documentação: `http://localhost:3000/api/docs`;
- execução dos testes pelo Swagger UI;
- usuário de teste criado na própria aplicação.

Credenciais não serão registradas nesta documentação.

## Ordem de execução

### Etapa 1 — Health check

Executar `GET /api/health` para confirmar que a API está disponível.

### Etapa 2 — Login

Executar `POST /api/auth/login` com credenciais de teste.

Validar:

- código HTTP;
- presença do token;
- estrutura do objeto `user`;
- valor do perfil retornado.

### Etapa 3 — Autorização

Utilizar o token retornado no botão **Authorize** do Swagger.

Validar o acesso às rotas protegidas.

### Etapa 4 — Usuários

Executar:

- `GET /api/users`;
- `POST /api/users`.

Validar:

- paginação;
- campos retornados;
- criação de usuário;
- códigos HTTP;
- ausência de informações sensíveis.

O defeito de exposição de `passwordHash` já foi registrado em [[7-Reporte-de-Defeitos]].

### Etapa 5 — Análises de bugs

Executar:

- `POST /api/bug-reviews`;
- `GET /api/bug-reviews`;
- `GET /api/bug-reviews/{id}`.

Validar:

- campos obrigatórios;
- resposta de análise;
- identificação da análise;
- consulta por ID;
- comportamento para ID inexistente;
- mensagens de erro.

### Etapa 6 — Severidades

Executar:

- `GET /api/severities`;
- `POST /api/severities`;
- `PUT /api/severities/{id}`.

Validar:

- consulta das severidades;
- cadastro;
- edição;
- campos obrigatórios;
- identificador inexistente;
- códigos HTTP.

### Etapa 7 — Documentação

Acessar `GET /api/docs` e comparar as rotas documentadas com as respostas reais observadas durante os testes.

## Casos de teste prioritários

| ID | Cenário | Resultado esperado |
|---|---|---|
| CT-001 | Login com credenciais válidas | HTTP 200 e token retornado |
| CT-002 | Login com credenciais inválidas | HTTP 401 |
| CT-003 | Consulta sem token | Acesso rejeitado |
| CT-004 | Consulta de usuários autenticada | HTTP 200 e resposta paginada |
| CT-005 | Cadastro de usuário | Resultado conforme contrato |
| CT-006 | Criação de análise de bug | Resultado conforme contrato |
| CT-007 | Consulta de análise por ID | Análise encontrada ou erro documentado |
| CT-008 | Consulta de severidades | Lista retornada |
| CT-009 | Health check | Serviço disponível |
| CT-010 | Exposição de informação sensível | Defeito registrado |

## Evidências

Para cada execução, registrar:

- endpoint;
- método HTTP;
- data;
- código de resposta;
- resultado obtido;
- resultado esperado;
- observações;
- identificação do defeito, quando aplicável.

As evidências devem ser sanitizadas.

Não registrar:

- senhas;
- tokens;
- passwordHash;
- chaves de API;
- dados pessoais desnecessários.

## Critérios de aprovação

Um caso será considerado aprovado quando:

- a requisição puder ser executada;
- o código HTTP estiver de acordo com o contrato;
- a estrutura da resposta estiver correta;
- os dados retornados forem adequados;
- não houver exposição indevida de informações.

## Critérios de reprovação

Um caso será considerado reprovado quando:

- ocorrer erro inesperado;
- o código HTTP estiver incorreto;
- faltar campo obrigatório na resposta;
- a resposta estiver diferente do Swagger;
- houver acesso sem autorização;
- houver exposição de informação sensível.

## Situação atual

Até o momento foram executados:

- login válido;
- login com credenciais inválidas;
- autorização do Swagger;
- consulta paginada de usuários.

Resultados confirmados:

- login válido retornou HTTP 200;
- login inválido retornou HTTP 401;
- consulta de usuários retornou HTTP 200;
- consulta de usuários retornou paginação;
- consulta de usuários expôs `passwordHash`.

Os demais casos ainda estão pendentes de execução.