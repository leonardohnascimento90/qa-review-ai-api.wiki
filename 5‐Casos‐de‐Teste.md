# Casos de Teste

## Convenções

- P0: prioridade crítica;
- P1: prioridade alta;
- P2: prioridade média;
- Resultado “Pendente”: ainda não executado;
- Resultado “Falhou”: comportamento diferente do esperado;
- Resultado “Passou”: comportamento confirmado na execução.

## CT-001 — Login com credenciais válidas

**Baseado na ISO/IEC/IEEE 29119-3:2021 — Test Documentation.**

### Identificação

- ID: CT-001
- Título: Validar login com credenciais válidas
- Prioridade: P0 — Crítica
- Rastreabilidade: RF-001 — Autenticação
- Endpoint: `POST /api/auth/login`

### Pré-condições

- API em execução;
- usuário de teste cadastrado;
- credenciais válidas disponíveis;
- acesso ao Swagger ou Postman.

### Dados de teste

- e-mail: credencial válida do ambiente local;
- senha: credencial válida do ambiente local.

### Passos

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Acessar a documentação Swagger ou a coleção Postman | A ferramenta deve estar disponível para envio da requisição |
| 2 | Informar um e-mail válido | O campo deve aceitar o e-mail informado |
| 3 | Informar uma senha válida | O campo deve aceitar a senha informada |
| 4 | Enviar `POST /api/auth/login` | A API deve processar a solicitação |
| 5 | Verificar o código HTTP retornado | A resposta deve retornar HTTP 200 |
| 6 | Verificar o corpo da resposta | A resposta deve conter um token JWT e os dados do usuário autenticado |
| 7 | Verificar os dados retornados | A senha não deve ser retornada na resposta |

### Pós-condições

- token JWT disponível para autorizar as rotas protegidas;
- sessão de teste registrada na ferramenta utilizada;
- nenhuma senha deve ser armazenada na evidência.

### Resultado da execução

- Resultado: Passou
- Código HTTP observado: 200
- Ferramenta: Swagger UI e Postman
- Evidência: execução realizada no ambiente local

### Observações

O token utilizado na execução não deve ser publicado na Wiki, no repositório ou em evidências públicas.

## CT-002 — Login com credenciais inválidas

- Prioridade: P0
- Endpoint: `POST /api/auth/login`
- Pré-condição: nenhuma
- Dados: senha inválida ou usuário inexistente
- Resultado esperado: HTTP 401
- Resultado observado: Passou
- Evidência: execução realizada no Swagger

## CT-003 — Consulta de usuários autenticada

- Prioridade: P0
- Endpoint: `GET /api/users`
- Pré-condição: token de administrador válido
- Dados: `page=1` e `limit=10`
- Resultado esperado: HTTP 200 e resposta paginada
- Resultado observado: Passou
- Evidência: resposta retornou `page`, `limit`, `total` e `items`

## CT-004 — Verificar dados retornados na consulta de usuários

- Prioridade: P0
- Endpoint: `GET /api/users`
- Pré-condição: token válido
- Resultado esperado: usuários retornados sem senha ou informações sensíveis
- Resultado observado: Falhou
- Defeito relacionado: BUG-001
- Evidência: resposta retornou o campo `passwordHash`

## CT-005 — Cadastro de usuário válido

- Prioridade: P1
- Endpoint: `POST /api/users`
- Pré-condição: token com permissão adequada
- Dados: corpo conforme schema `CreateUserRequest`
- Resultado esperado: usuário criado com código HTTP definido no Swagger
- Resultado observado: Passou
- Código HTTP observado: 201
- Evidência: execução realizada no Postman

## CT-006 — Cadastro de usuário com dados inválidos

- Prioridade: P1
- Endpoint: `POST /api/users`
- Pré-condição: token válido
- Dados: campos obrigatórios ausentes ou inválidos
- Resultado esperado: erro de validação e nenhuma criação
- Resultado observado: Pendente

## CT-007 — Criar análise de bug

- Prioridade: P0
- Endpoint: `POST /api/bug-reviews`
- Pré-condição: token válido
- Dados: corpo conforme schema `BugReviewRequest`
- Resultado esperado: análise criada e resposta conforme `BugReviewResponse`
- Resultado observado: Pendente

## CT-008 — Consultar análises de bug

- Prioridade: P1
- Endpoint: `GET /api/bug-reviews`
- Pré-condição: token válido
- Resultado esperado: lista de análises conforme contrato
- Resultado observado: Pendente

## CT-009 — Consultar análise por ID

- Prioridade: P1
- Endpoint: `GET /api/bug-reviews/{id}`
- Pré-condição: análise existente
- Dados: identificador válido
- Resultado esperado: análise correspondente retornada
- Resultado observado: Pendente

## CT-010 — Consultar análise com ID inexistente

- Prioridade: P1
- Endpoint: `GET /api/bug-reviews/{id}`
- Pré-condição: token válido
- Dados: identificador inexistente
- Resultado esperado: código de erro documentado, sem stack trace
- Resultado observado: Pendente

## CT-011 — Consultar severidades

- Prioridade: P1
- Endpoint: `GET /api/severities`
- Pré-condição: token válido
- Resultado esperado: severidades retornadas conforme schema da API
- Resultado observado: Pendente

## CT-012 — Cadastrar severidade

- Prioridade: P1
- Endpoint: `POST /api/severities`
- Pré-condição: token com permissão adequada
- Dados: corpo conforme schema `SeverityCriterionRequest`
- Resultado esperado: severidade cadastrada conforme contrato
- Resultado observado: Pendente

## CT-013 — Editar severidade

- Prioridade: P1
- Endpoint: `PUT /api/severities/{id}`
- Pré-condição: severidade existente e token válido
- Dados: identificador e corpo válido
- Resultado esperado: severidade atualizada
- Resultado observado: Pendente

## CT-014 — Health check

- Prioridade: P1
- Endpoint: `GET /api/health`
- Pré-condição: API em execução
- Resultado esperado: serviço disponível e resposta conforme contrato
- Resultado observado: Passou
- Evidência: teste K6 `performance/health-smoke.js`
- Execução: 5 requisições, 0% de falhas, 100% dos checks aprovados
- Tempo p95: 10,26 ms

## CT-015 — Acessar documentação Swagger

- Prioridade: P2
- Endpoint: `GET /api/docs`
- Pré-condição: API em execução
- Resultado esperado: Swagger UI carregado
- Resultado observado: Passou
- Evidência: documentação acessada em ambiente local

## Resumo da execução manual

- Casos documentados: 15
- Casos executados manualmente no Swagger/K6: 5
- Casos aprovados manualmente: 4
- Casos reprovados manualmente: 1
- Casos pendentes de execução manual: 10
- Defeitos encontrados: 1

## Cobertura automatizada complementar

Além da execução manual, o comando `npm test` foi executado com sucesso:

- 23 testes automatizados aprovados;
- 0 testes automatizados reprovados;
- cobertura de Statements: 74,11%;
- cobertura de Branches: 67,35%;
- cobertura de Functions: 66,12%;
- cobertura de Lines: 73,16%.

Os testes automatizados cobrem cenários de autenticação, usuários, análises de bugs, severidades, autorização, validações e classificação de severidade.

## Observação

Os casos marcados como “Pendente” ainda não foram executados manualmente no Swagger.
