# Cenários e Casos de Teste

**Baseado na ISO/IEC/IEEE 29119-3:2021 — Test Documentation.**

## 1. Objetivo

Este documento apresenta os cenários e casos de teste definidos para a validação manual da QA Review AI API.

Os casos foram elaborados considerando:

- funcionalidades implementadas;
- requisitos e regras de negócio;
- autenticação JWT;
- permissões por perfil;
- validações de entrada;
- códigos HTTP;
- estrutura das respostas;
- critérios de severidade;
- cobertura existente nos testes automatizados.

A execução manual será realizada principalmente por meio do Swagger UI e do Postman, permitindo comparar o comportamento observado com o resultado esperado de cada caso de teste.

## 2. Padrão de identificação

Os casos de teste utilizam o padrão:

CT-[MÓDULO]-[NÚMERO]

### Prefixos utilizados

| Prefixo | Módulo |
|---|---|
| CT-AUTH | Autenticação e autorização |
| CT-USER | Usuários |
| CT-BUG | Análises de bugs |
| CT-SEV | Critérios de severidade |
| CT-HEALTH | Health check |
| CT-DOCS | Documentação Swagger |

### Exemplos

- `CT-AUTH-001` — primeiro caso do módulo de autenticação;
- `CT-USER-001` — primeiro caso do módulo de usuários;
- `CT-BUG-001` — primeiro caso do módulo de análises de bugs.

## 3. Estrutura dos casos de teste

Cada caso de teste deverá apresentar:

- ID: identificador único;
- título: objetivo do teste;
- prioridade: ordem de importância para execução;
- rastreabilidade: requisito relacionado;
- endpoint: operação da API utilizada;
- pré-condições: condições necessárias antes da execução;
- dados de teste: informações utilizadas na requisição;
- passos: ações realizadas pelo testador;
- resultados esperados: comportamento esperado para cada passo;
- pós-condições: situação esperada após o teste;
- resultado da execução: comportamento observado;
- status: Passou, Falhou ou Pendente;
- evidência: referência para a evidência coletada;
- observações: informações adicionais relevantes.

Os campos de resultado, status, evidência e observações serão atualizados durante a execução manual.

## 4. Cobertura planejada

| Módulo | Casos planejados |
|---|---:|
| Autenticação e autorização | 4 |
| Usuários | 2 |
| Análises de bugs | 4 |
| Critérios de severidade | 3 |
| Health check | 1 |
| Documentação Swagger | 1 |
| **Total** | **15** |

A quantidade representa a cobertura manual inicialmente planejada para a API e poderá ser ajustada conforme novos cenários forem identificados durante a execução exploratória.

## 5. Critérios para atualização

Um caso somente será considerado concluído quando:

- tiver sido executado no Swagger ou Postman;
- o código HTTP tiver sido registrado;
- o resultado observado tiver sido comparado ao esperado;
- a evidência necessária tiver sido coletada;
- o status tiver sido atualizado;
- eventual defeito tiver sido relacionado ao caso de teste.

## 6. Autenticação e autorização

### CT-AUTH-001 — Login com credenciais válidas

**Baseado na ISO/IEC/IEEE 29119-3:2021 — Test Documentation.**

### Identificação

- ID: CT-AUTH-001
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

---

### CT-AUTH-002 — Login com credenciais inválidas

**Baseado na ISO/IEC/IEEE 29119-3:2021 — Test Documentation.**

### Identificação

- ID: CT-AUTH-002
- Título: Validar rejeição de login com credenciais inválidas
- Prioridade: P0 — Crítica
- Rastreabilidade: RF-001 — Autenticação
- Endpoint: `POST /api/auth/login`

### Pré-condições

- API em execução;
- acesso ao Swagger ou Postman;
- usuário inexistente ou senha inválida disponível para o teste.

### Dados de teste

- e-mail válido com senha inválida ou e-mail não cadastrado;
- senha propositalmente incorreta.

### Passos

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Acessar o endpoint `POST /api/auth/login` | O endpoint deve estar disponível |
| 2 | Informar as credenciais inválidas | Os dados devem ser aceitos para processamento |
| 3 | Enviar a requisição | A API deve rejeitar a autenticação |
| 4 | Verificar o código HTTP retornado | A resposta deve retornar HTTP 401 |
| 5 | Verificar o corpo da resposta | Deve ser apresentada uma mensagem de credenciais inválidas |
| 6 | Verificar os dados retornados | A resposta não deve conter token JWT nem senha |

### Pós-condições

- nenhum token deve ser gerado;
- o usuário não deve ser autenticado;
- nenhuma alteração deve ser realizada nos dados da aplicação.

### Resultado da execução

- Resultado: Passou
- Código HTTP observado: 401
- Ferramenta: Swagger UI
- Evidência: execução realizada no ambiente local

### Observações

O cenário confirma que a API rejeita credenciais inválidas e impede a criação de uma sessão autenticada.

---

## 6. Autenticação e autorização

### CT-AUTH-003 — Autorizar acesso às rotas protegidas

**Baseado na ISO/IEC/IEEE 29119-3:2021 — Test Documentation.**

### Identificação

- ID: CT-AUTH-003
- Título: Validar autorização com token JWT válido
- Prioridade: P0 — Crítica
- Rastreabilidade: RF-002 — Proteção de rotas
- Endpoint relacionado: `GET /api/users`

### Pré-condições

- API em execução;
- usuário administrador existente;
- credenciais válidas;
- token JWT obtido no login;
- acesso ao Swagger UI.

### Passos

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Executar `POST /api/auth/login` com credenciais válidas | A API deve retornar HTTP 200 |
| 2 | Copiar o token JWT retornado | O token deve estar disponível para autorização |
| 3 | Clicar em **Authorize** no Swagger | A janela de autorização deve ser apresentada |
| 4 | Informar o token no formato aceito pela documentação | O token deve ser aceito |
| 5 | Confirmar a autorização | O Swagger deve indicar que as rotas estão autorizadas |
| 6 | Executar uma rota protegida | A API deve processar a requisição autenticada |

### Pós-condições

- Swagger autorizado durante a sessão;
- token não deve ser publicado em evidências.

### Resultado da execução

- Resultado: Passou
- Ferramenta: Swagger UI
- Evidência: autorização realizada no ambiente local

---

### CT-AUTH-004 — Acesso a rota protegida sem token

**Baseado na ISO/IEC/IEEE 29119-3:2021 — Test Documentation.**

### Identificação

- ID: CT-AUTH-004
- Título: Validar bloqueio de rota protegida sem token
- Prioridade: P0 — Crítica
- Rastreabilidade: RF-002 — Proteção de rotas
- Endpoint: `GET /api/users`

### Pré-condições

- API em execução;
- acesso ao Swagger ou Postman;
- nenhuma autorização configurada.

### Passos

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Remover ou não informar o token JWT | A requisição deve ser enviada sem autenticação |
| 2 | Executar `GET /api/users` | A API deve rejeitar a solicitação |
| 3 | Verificar o código HTTP retornado | Deve ser retornado o código de erro documentado para ausência de autenticação |
| 4 | Verificar o corpo da resposta | A mensagem deve informar que a autenticação é necessária |

### Pós-condições

- nenhum dado de usuário deve ser retornado;
- nenhuma alteração deve ocorrer na aplicação.

### Resultado da execução

- Resultado: Pendente
- Evidência: ainda não coletada

---

## 7. Usuários

### CT-USER-001 — Consulta de usuários autenticada

**Baseado na ISO/IEC/IEEE 29119-3:2021 — Test Documentation.**

### Identificação

- ID: CT-USER-001
- Título: Validar consulta paginada de usuários
- Prioridade: P0 — Crítica
- Rastreabilidade: RF-004 — Gerenciamento de usuários
- Endpoint: `GET /api/users`

### Pré-condições

- API em execução;
- token de administrador válido;
- Swagger ou Postman autorizado.

### Dados de teste

- `page=1`;
- `limit=10`.

### Passos

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Autorizar a ferramenta com token de administrador | A rota deve estar disponível para execução |
| 2 | Informar `page=1` e `limit=10` | Os parâmetros devem ser aceitos |
| 3 | Executar `GET /api/users` | A API deve retornar HTTP 200 |
| 4 | Verificar a estrutura da resposta | A resposta deve conter `page`, `limit`, `total` e `items` |
| 5 | Verificar os registros retornados | Os usuários cadastrados devem ser apresentados |

### Pós-condições

- nenhum usuário deve ser alterado;
- a resposta deve ser registrada sem expor dados sensíveis.

### Resultado da execução

- Resultado: Passou com ressalva
- Código HTTP observado: 200
- Ferramenta: Swagger UI e Postman
- Evidência: resposta paginada registrada
- Defeito relacionado: BUG-001

---

### CT-USER-002 — Cadastro de usuário válido

**Baseado na ISO/IEC/IEEE 29119-3:2021 — Test Documentation.**

### Identificação

- ID: CT-USER-002
- Título: Validar cadastro de usuário com dados válidos
- Prioridade: P1 — Alta
- Rastreabilidade: RF-004 — Gerenciamento de usuários
- Endpoint: `POST /api/users`

### Pré-condições

- API em execução;
- token com permissão adequada;
- e-mail de teste ainda não cadastrado;
- corpo conforme o schema `CreateUserRequest`.

### Passos

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Autorizar a ferramenta com token válido | A rota deve estar disponível |
| 2 | Informar nome, e-mail, senha e perfil válidos | Os dados devem ser aceitos |
| 3 | Enviar `POST /api/users` | A API deve criar o usuário |
| 4 | Verificar o código HTTP retornado | Deve ser retornado HTTP 201 |
| 5 | Verificar o corpo da resposta | O usuário criado deve ser retornado sem expor a senha |
| 6 | Consultar os usuários cadastrados | O novo usuário deve estar disponível na lista |

### Pós-condições

- usuário de teste criado;
- senha não deve aparecer na evidência.

### Resultado da execução

- Resultado: Passou
- Código HTTP observado: 201
- Ferramenta: Postman
- Evidência: [Postman — cadastro de usuário](https://github.com/leonardohnascimento90/qa-review-ai-api/blob/main/qa/evidence/evidence-postman-user-created.png.png)

---

## 8. Análises de bugs

### CT-BUG-001 — Criar análise de bug com dados válidos

**Baseado na ISO/IEC/IEEE 29119-3:2021 — Test Documentation.**

### Identificação

- ID: CT-BUG-001
- Título: Validar criação de análise de bug
- Prioridade: P0 — Crítica
- Rastreabilidade: RF-005 — Análise de relatos de bugs
- Endpoint: `POST /api/bug-reviews`

### Pré-condições

- API em execução;
- token JWT válido;
- corpo conforme o schema `BugReviewRequest`;
- modo de IA disponível.

### Passos

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Autorizar a ferramenta com token válido | A rota deve estar disponível |
| 2 | Informar a descrição do bug e os dados de impacto | Os dados devem ser aceitos |
| 3 | Enviar `POST /api/bug-reviews` | A API deve criar a análise |
| 4 | Verificar o código HTTP retornado | Deve ser retornado HTTP 201 |
| 5 | Verificar o corpo da resposta | A resposta deve conter a análise estruturada |
| 6 | Verificar os campos da análise | A resposta deve apresentar severidade, informações ausentes e resultado esperado conforme o contrato |

### Pós-condições

- análise criada;
- identificador da análise disponível para consultas posteriores.

### Resultado da execução

- Resultado: Passou
- Código HTTP observado: 201
- Ferramenta: Postman
- Evidência: execução registrada na coleção Postman

---

### CT-BUG-002 — Consultar análises de bug

**Baseado na ISO/IEC/IEEE 29119-3:2021 — Test Documentation.**

### Identificação

- ID: CT-BUG-002
- Título: Validar consulta das análises de bug
- Prioridade: P1 — Alta
- Rastreabilidade: RF-005 — Análise de relatos de bugs
- Endpoint: `GET /api/bug-reviews`

### Pré-condições

- API em execução;
- token JWT válido;
- pelo menos uma análise cadastrada.

### Passos

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Autorizar a ferramenta com token válido | A rota deve estar disponível |
| 2 | Executar `GET /api/bug-reviews` | A API deve processar a consulta |
| 3 | Verificar o código HTTP retornado | Deve ser retornado HTTP 200 |
| 4 | Verificar a resposta | As análises cadastradas devem ser retornadas conforme o contrato |

### Pós-condições

- nenhuma análise deve ser alterada.

### Resultado da execução

- Resultado: Passou
- Código HTTP observado: 200
- Ferramenta: Postman
- Evidência: execução registrada na coleção Postman

---

### CT-BUG-003 — Consultar análise por ID válido

**Baseado na ISO/IEC/IEEE 29119-3:2021 — Test Documentation.**

### Identificação

- ID: CT-BUG-003
- Título: Validar consulta de análise por identificador
- Prioridade: P1 — Alta
- Rastreabilidade: RF-005 — Análise de relatos de bugs
- Endpoint: `GET /api/bug-reviews/{id}`

### Pré-condições

- API em execução;
- token JWT válido;
- identificador de uma análise existente.

### Passos

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Criar ou consultar uma análise existente | Um identificador válido deve estar disponível |
| 2 | Informar o identificador na rota | O parâmetro deve ser aceito |
| 3 | Executar `GET /api/bug-reviews/{id}` | A API deve processar a consulta |
| 4 | Verificar o código HTTP retornado | Deve ser retornado HTTP 200 |
| 5 | Comparar o identificador retornado | A análise apresentada deve corresponder ao ID informado |

### Pós-condições

- nenhuma análise deve ser alterada.

### Resultado da execução

- Resultado: Passou
- Código HTTP observado: 200
- Ferramenta: Postman
- Evidência: execução registrada na coleção Postman

---

### CT-BUG-004 — Consultar análise com ID inexistente

**Baseado na ISO/IEC/IEEE 29119-3:2021 — Test Documentation.**

### Identificação

- ID: CT-BUG-004
- Título: Validar tratamento de identificador inexistente
- Prioridade: P1 — Alta
- Rastreabilidade: RF-005 — Análise de relatos de bugs
- Endpoint: `GET /api/bug-reviews/{id}`

### Pré-condições

- API em execução;
- token JWT válido;
- identificador que não exista na aplicação.

### Passos

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Informar um identificador inexistente | O parâmetro deve ser enviado à API |
| 2 | Executar `GET /api/bug-reviews/{id}` | A API deve processar a consulta |
| 3 | Verificar o código HTTP retornado | Deve ser retornado o erro documentado para recurso inexistente |
| 4 | Verificar o corpo da resposta | A mensagem deve ser padronizada e não deve apresentar stack trace |

### Pós-condições

- nenhuma análise deve ser criada ou alterada.

### Resultado da execução

- Resultado: Pendente
- Evidência: ainda não coletada

---

## 9. Critérios de severidade

### CT-SEV-001 — Consultar critérios de severidade

**Baseado na ISO/IEC/IEEE 29119-3:2021 — Test Documentation.**

### Identificação

- ID: CT-SEV-001
- Título: Validar consulta dos critérios de severidade
- Prioridade: P1 — Alta
- Rastreabilidade: RF-006 — Critérios de severidade
- Endpoint: `GET /api/severities`

### Pré-condições

- API em execução;
- token JWT válido.

### Passos

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Autorizar a ferramenta com token válido | A rota deve estar disponível |
| 2 | Executar `GET /api/severities` | A API deve processar a consulta |
| 3 | Verificar o código HTTP retornado | Deve ser retornado HTTP 200 |
| 4 | Verificar o corpo da resposta | Os critérios de severidade devem ser retornados conforme o contrato |

### Pós-condições

- nenhum critério deve ser alterado.

### Resultado da execução

- Resultado: Passou
- Código HTTP observado: 200
- Ferramenta: Postman
- Evidência: execução registrada na coleção Postman

---

### CT-SEV-002 — Cadastrar critério de severidade

**Baseado na ISO/IEC/IEEE 29119-3:2021 — Test Documentation.**

### Identificação

- ID: CT-SEV-002
- Título: Validar cadastro de critério de severidade
- Prioridade: P1 — Alta
- Rastreabilidade: RF-006 — Critérios de severidade
- Endpoint: `POST /api/severities`

### Pré-condições

- API em execução;
- token com permissão adequada;
- corpo conforme o schema apresentado no Swagger.

### Passos

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Consultar o schema do endpoint no Swagger | Os campos obrigatórios devem ser identificados |
| 2 | Informar dados válidos conforme o schema | A requisição deve estar de acordo com o contrato |
| 3 | Enviar `POST /api/severities` | A API deve processar o cadastro |
| 4 | Verificar o código HTTP retornado | O código deve corresponder ao comportamento documentado no Swagger |
| 5 | Verificar o corpo da resposta | O novo critério deve ser retornado conforme o contrato |

### Pós-condições

- critério criado ou resultado de validação registrado;
- nenhum token deve aparecer na evidência.

### Resultado da execução

- Resultado: Pendente
- Evidência: ainda não coletada

---

### CT-SEV-003 — Editar critério de severidade

**Baseado na ISO/IEC/IEEE 29119-3:2021 — Test Documentation.**

### Identificação

- ID: CT-SEV-003
- Título: Validar edição de critério de severidade
- Prioridade: P1 — Alta
- Rastreabilidade: RF-006 — Critérios de severidade
- Endpoint: `PUT /api/severities/{id}`

### Pré-condições

- API em execução;
- token com permissão adequada;
- critério de severidade existente;
- identificador válido;
- corpo conforme o schema apresentado no Swagger.

### Passos

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Consultar os critérios existentes | Um identificador válido deve estar disponível |
| 2 | Informar o identificador na rota | O parâmetro deve ser aceito |
| 3 | Informar dados válidos para atualização | O corpo deve respeitar o contrato |
| 4 | Enviar `PUT /api/severities/{id}` | A API deve processar a atualização |
| 5 | Verificar o código HTTP retornado | O código deve corresponder ao comportamento documentado |
| 6 | Consultar novamente o critério | Os dados atualizados devem ser apresentados |

### Pós-condições

- critério atualizado ou resultado de validação registrado.

### Resultado da execução

- Resultado: Pendente
- Evidência: ainda não coletada

---

## 10. Health check

### CT-HEALTH-001 — Verificar disponibilidade da API

**Baseado na ISO/IEC/IEEE 29119-3:2021 — Test Documentation.**

### Identificação

- ID: CT-HEALTH-001
- Título: Validar resposta do health check
- Prioridade: P1 — Alta
- Rastreabilidade: RF-010 — Health check
- Endpoint: `GET /api/health`

### Pré-condições

- API em execução;
- acesso ao endpoint.

### Passos

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Enviar `GET /api/health` | A API deve responder |
| 2 | Verificar o código HTTP | Deve ser retornado HTTP 200 |
| 3 | Verificar o corpo da resposta | A resposta deve conter conteúdo |
| 4 | Executar o smoke test K6 | O teste deve apresentar taxa de falha inferior a 1% |

### Pós-condições

- nenhum dado da aplicação deve ser alterado.

### Resultado da execução

- Resultado: Passou
- Código HTTP observado: 200
- Ferramentas: Swagger UI e Grafana K6
- Execução K6: 5 requisições, 0% de falhas e 100% dos checks aprovados
- p95 observado: 10,26 ms
- Evidência: `performance/health-smoke.js`

---

## 11. Documentação Swagger

### CT-DOCS-001 — Acessar documentação da API

**Baseado na ISO/IEC/IEEE 29119-3:2021 — Test Documentation.**

### Identificação

- ID: CT-DOCS-001
- Título: Validar acesso à documentação Swagger
- Prioridade: P2 — Média
- Rastreabilidade: RN-008 — Documentação da API
- Endpoint: `GET /api/docs`

### Pré-condições

- API em execução;
- navegador disponível.

### Passos

| Passo | Ação | Resultado esperado |
|---|---|---|
| 1 | Acessar `http://localhost:3000/api/docs` | A página Swagger UI deve ser carregada |
| 2 | Verificar o título da API | O título QA Review AI API deve ser apresentado |
| 3 | Verificar a lista de endpoints | As rotas documentadas devem ser exibidas |
| 4 | Expandir um endpoint | Parâmetros, corpo e respostas devem ser apresentados |
| 5 | Verificar a opção de autorização | O Swagger deve permitir informar o token para rotas protegidas |

### Pós-condições

- nenhuma alteração deve ocorrer na aplicação.

### Resultado da execução

- Resultado: Passou
- Ferramenta: Swagger UI
- Evidência: documentação acessada em ambiente local

---

## 12. Resumo da execução atual

| Módulo | Casos planejados | Aprovados | Reprovados | Pendentes |
|---|---:|---:|---:|---:|
| Autenticação e autorização | 4 | 2 | 0 | 2 |
| Usuários | 2 | 1 | 0 | 1 |
| Análises de bugs | 4 | 3 | 0 | 1 |
| Critérios de severidade | 3 | 1 | 0 | 2 |
| Health check | 1 | 1 | 0 | 0 |
| Documentação Swagger | 1 | 1 | 0 | 0 |
| **Total** | **15** | **9** | **0** | **6** |

### Defeito relacionado

- `BUG-001` — Endpoint de usuários expõe `passwordHash`
- Severidade: S2 — Alta
- Status: Aberto
- Caso relacionado: `CT-USER-001`

### Observação

Os casos pendentes não devem ser apresentados como aprovados. Seus resultados serão atualizados somente após execução real no Swagger ou Postman.