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

**CT-AUTH-001 — Login com credenciais válidas**

| ID | CT-AUTH-001 |
|---|---|
| **Título** | Validar que o usuário consegue realizar login utilizando credenciais válidas |
| **Prioridade** | Alta |
| **Rastreabilidade** | RF-001 — Autenticação |
| **Pré-Condições** | - API em execução<br>- Usuário previamente cadastrado<br>- E-mail válido<br>- Senha válida<br>- Acesso ao Swagger UI ou Postman |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar a documentação Swagger ou a coleção Postman | A ferramenta deve estar disponível para execução da requisição |
| Passo 2 | Informar um e-mail válido | O e-mail deve ser aceito pela API |
| Passo 3 | Informar uma senha válida | A senha deve ser aceita pela API |
| Passo 4 | Submeter a requisição `POST /api/auth/login` | A API deve processar a solicitação |
| Passo 5 | Verificar o código HTTP retornado | A resposta deve retornar HTTP 200 |
| Passo 6 | Verificar o corpo da resposta | A resposta deve conter um token JWT e os dados do usuário autenticado |

| Pós-Condições | - Usuário autenticado<br>- Token JWT disponível para autorização das rotas protegidas |
|---|---|

---

---

### CT-AUTH-002 — Login com credenciais inválidas

| ID | CT-AUTH-002 |
|---|---|
| **Título** | Validar que o login é rejeitado ao utilizar credenciais inválidas |
| **Prioridade** | Alta |
| **Rastreabilidade** | RF-001 — Autenticação |
| **Pré-Condições** | - API em execução<br>- Acesso ao Swagger UI ou Postman<br>- E-mail inexistente ou senha inválida |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar o endpoint `POST /api/auth/login` | O endpoint deve estar disponível |
| Passo 2 | Informar credenciais inválidas | Os dados devem ser aceitos para processamento |
| Passo 3 | Submeter a requisição | A API deve rejeitar a autenticação |
| Passo 4 | Verificar o código HTTP retornado | A resposta deve retornar HTTP 401 |
| Passo 5 | Verificar o corpo da resposta | Deve ser apresentada uma mensagem de credenciais inválidas |

| Pós-Condições | Nenhum token deve ser gerado e o usuário não deve ser autenticado |
|---|---|

**Resultado da execução:** Passou — HTTP 401.

---

## 6. Autenticação e autorização

### CT-AUTH-003 — Autorizar acesso às rotas protegidas

| ID | CT-AUTH-003 |
|---|---|
| **Título** | Validar autorização de rotas protegidas com token JWT válido |
| **Prioridade** | Alta |
| **Rastreabilidade** | RF-002 — Proteção de rotas |
| **Pré-Condições** | - API em execução<br>- Usuário administrador cadastrado<br>- Credenciais válidas<br>- Acesso ao Swagger UI |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Executar `POST /api/auth/login` com credenciais válidas | A API deve retornar HTTP 200 |
| Passo 2 | Copiar o token retornado | O token deve estar disponível para autorização |
| Passo 3 | Clicar em **Authorize** no Swagger | A janela de autorização deve ser apresentada |
| Passo 4 | Informar o token JWT | O token deve ser aceito |
| Passo 5 | Confirmar a autorização | O Swagger deve indicar que a autorização foi concluída |
| Passo 6 | Executar uma rota protegida | A API deve processar a requisição autenticada |

| Pós-Condições | As rotas protegidas permanecem autorizadas durante a sessão de teste |
|---|---|

**Resultado da execução:** Passou.

---

### CT-AUTH-004 — Acesso a rota protegida sem token

| ID | CT-AUTH-004 |
|---|---|
| **Título** | Validar bloqueio de rota protegida sem autenticação |
| **Prioridade** | Alta |
| **Rastreabilidade** | RF-002 — Proteção de rotas |
| **Pré-Condições** | - API em execução<br>- Acesso ao Swagger UI ou Postman<br>- Nenhum token configurado |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Remover a autorização existente | A requisição deve ser enviada sem token |
| Passo 2 | Executar `GET /api/users` | A API deve rejeitar a solicitação |
| Passo 3 | Verificar o código HTTP retornado | Deve ser retornado o código de erro documentado para ausência de autenticação |
| Passo 4 | Verificar o corpo da resposta | A mensagem deve informar que a autenticação é necessária |

| Pós-Condições | Nenhum dado de usuário deve ser retornado |
|---|---|

**Resultado da execução:** Pendente.

---

## 7. Usuários

### CT-USER-001 — Consulta paginada de usuários

| ID | CT-USER-001 |
|---|---|
| **Título** | Validar consulta paginada de usuários autenticada |
| **Prioridade** | Alta |
| **Rastreabilidade** | RF-004 — Gerenciamento de usuários |
| **Pré-Condições** | - API em execução<br>- Token de administrador válido<br>- Swagger UI ou Postman autorizado |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Informar `page=1` e `limit=10` | Os parâmetros devem ser aceitos |
| Passo 2 | Executar `GET /api/users` | A API deve retornar HTTP 200 |
| Passo 3 | Verificar a estrutura da resposta | A resposta deve conter `page`, `limit`, `total` e `items` |
| Passo 4 | Verificar os registros retornados | Os usuários cadastrados devem ser apresentados |

| Pós-Condições | Nenhum usuário deve ser alterado |
|---|---|

**Resultado da execução:** Passou com ressalva — HTTP 200. Foi identificado o retorno do campo `passwordHash`.

---

### CT-USER-002 — Cadastro de usuário válido

| ID | CT-USER-002 |
|---|---|
| **Título** | Validar cadastro de usuário com dados válidos |
| **Prioridade** | Alta |
| **Rastreabilidade** | RF-004 — Gerenciamento de usuários |
| **Pré-Condições** | - API em execução<br>- Token com permissão adequada<br>- E-mail ainda não cadastrado<br>- Corpo conforme o schema `CreateUserRequest` |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Informar nome, e-mail, senha e perfil válidos | Os dados devem ser aceitos |
| Passo 2 | Submeter `POST /api/users` | A API deve criar o usuário |
| Passo 3 | Verificar o código HTTP retornado | A resposta deve retornar HTTP 201 |
| Passo 4 | Verificar o corpo da resposta | O usuário criado deve ser retornado conforme o contrato |

| Pós-Condições | O usuário deve permanecer cadastrado para consultas posteriores |
|---|---|

**Resultado da execução:** Passou — HTTP 201.

---

## 8. Análises de bugs

### CT-BUG-001 — Criar análise de bug com dados válidos

| ID | CT-BUG-001 |
|---|---|
| **Título** | Validar criação de análise de bug com dados válidos |
| **Prioridade** | Alta |
| **Rastreabilidade** | RF-005 — Análise de relatos de bugs |
| **Pré-Condições** | - API em execução<br>- Token JWT válido<br>- Corpo conforme o schema `BugReviewRequest` |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Autorizar a ferramenta com token válido | A rota deve estar disponível |
| Passo 2 | Informar a descrição e os dados de impacto | Os dados devem ser aceitos |
| Passo 3 | Submeter `POST /api/bug-reviews` | A API deve criar a análise |
| Passo 4 | Verificar o código HTTP retornado | A resposta deve retornar HTTP 201 |
| Passo 5 | Verificar o corpo da resposta | A análise estruturada deve ser apresentada |

| Pós-Condições | A análise deve permanecer disponível para consulta |
|---|---|

**Resultado da execução:** Passou — HTTP 201.

---

### CT-BUG-002 — Consultar análises de bug

| ID | CT-BUG-002 |
|---|---|
| **Título** | Validar consulta das análises de bug |
| **Prioridade** | Média |
| **Rastreabilidade** | RF-005 — Análise de relatos de bugs |
| **Pré-Condições** | - API em execução<br>- Token JWT válido<br>- Pelo menos uma análise cadastrada |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Autorizar a ferramenta com token válido | A rota deve estar disponível |
| Passo 2 | Executar `GET /api/bug-reviews` | A API deve retornar HTTP 200 |
| Passo 3 | Verificar o corpo da resposta | As análises cadastradas devem ser retornadas conforme o contrato |

| Pós-Condições | Nenhuma análise deve ser alterada |
|---|---|

**Resultado da execução:** Passou — HTTP 200.

---

### CT-BUG-003 — Consultar análise por ID válido

| ID | CT-BUG-003 |
|---|---|
| **Título** | Validar consulta de análise por identificador válido |
| **Prioridade** | Média |
| **Rastreabilidade** | RF-005 — Análise de relatos de bugs |
| **Pré-Condições** | - API em execução<br>- Token JWT válido<br>- Identificador de análise existente |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Informar um identificador existente | O parâmetro deve ser aceito |
| Passo 2 | Executar `GET /api/bug-reviews/{id}` | A API deve retornar HTTP 200 |
| Passo 3 | Verificar o identificador retornado | A análise deve corresponder ao identificador informado |

| Pós-Condições | Nenhuma análise deve ser alterada |
|---|---|

**Resultado da execução:** Passou — HTTP 200.

---

### CT-BUG-004 — Consultar análise com ID inexistente

| ID | CT-BUG-004 |
|---|---|
| **Título** | Validar tratamento de identificador de análise inexistente |
| **Prioridade** | Média |
| **Rastreabilidade** | RF-005 — Análise de relatos de bugs |
| **Pré-Condições** | - API em execução<br>- Token JWT válido<br>- Identificador inexistente |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Informar um identificador inexistente | O parâmetro deve ser enviado à API |
| Passo 2 | Executar `GET /api/bug-reviews/{id}` | A API deve processar a consulta |
| Passo 3 | Verificar o código HTTP retornado | Deve ser retornado o código de erro documentado |
| Passo 4 | Verificar o corpo da resposta | A mensagem deve ser padronizada e não apresentar stack trace |

| Pós-Condições | Nenhuma análise deve ser criada ou alterada |
|---|---|

**Resultado da execução:** Pendente.

---

## 9. Critérios de severidade

### CT-SEV-001 — Consultar critérios de severidade

| ID | CT-SEV-001 |
|---|---|
| **Título** | Validar consulta dos critérios de severidade |
| **Prioridade** | Média |
| **Rastreabilidade** | RF-006 — Critérios de severidade |
| **Pré-Condições** | - API em execução<br>- Token JWT válido |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Autorizar a ferramenta com token válido | A rota deve estar disponível |
| Passo 2 | Executar `GET /api/severities` | A API deve retornar HTTP 200 |
| Passo 3 | Verificar o corpo da resposta | Os critérios devem ser apresentados conforme o contrato |

| Pós-Condições | Nenhum critério deve ser alterado |
|---|---|

**Resultado da execução:** Passou — HTTP 200.

---

### CT-SEV-002 — Cadastrar critério de severidade

| ID | CT-SEV-002 |
|---|---|
| **Título** | Validar cadastro de critério de severidade |
| **Prioridade** | Média |
| **Rastreabilidade** | RF-006 — Critérios de severidade |
| **Pré-Condições** | - API em execução<br>- Token com permissão adequada<br>- Corpo conforme o schema apresentado no Swagger |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Consultar o schema do endpoint no Swagger | Os campos obrigatórios devem ser identificados |
| Passo 2 | Informar dados válidos conforme o schema | A requisição deve respeitar o contrato |
| Passo 3 | Submeter `POST /api/severities` | A API deve processar o cadastro |
| Passo 4 | Verificar o código HTTP retornado | O código deve corresponder ao comportamento documentado |
| Passo 5 | Verificar o corpo da resposta | O critério criado deve ser retornado conforme o contrato |

| Pós-Condições | O critério criado deve permanecer disponível para consulta |
|---|---|

**Resultado da execução:** Pendente.

---

### CT-SEV-003 — Editar critério de severidade

| ID | CT-SEV-003 |
|---|---|
| **Título** | Validar edição de critério de severidade |
| **Prioridade** | Média |
| **Rastreabilidade** | RF-006 — Critérios de severidade |
| **Pré-Condições** | - API em execução<br>- Token com permissão adequada<br>- Critério existente<br>- Identificador válido<br>- Corpo conforme o schema do Swagger |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Consultar os critérios existentes | Um identificador válido deve estar disponível |
| Passo 2 | Informar o identificador na rota | O parâmetro deve ser aceito |
| Passo 3 | Informar dados válidos para atualização | O corpo deve respeitar o contrato |
| Passo 4 | Submeter `PUT /api/severities/{id}` | A API deve processar a atualização |
| Passo 5 | Verificar o código HTTP retornado | O código deve corresponder ao comportamento documentado |
| Passo 6 | Consultar novamente o critério | Os dados atualizados devem ser apresentados |

| Pós-Condições | O critério deve permanecer atualizado |
|---|---|

**Resultado da execução:** Pendente.

---

## 10. Health check

### CT-HEALTH-001 — Verificar disponibilidade da API

| ID | CT-HEALTH-001 |
|---|---|
| **Título** | Validar resposta do health check |
| **Prioridade** | Média |
| **Rastreabilidade** | RF-010 — Health check |
| **Pré-Condições** | - API em execução<br>- Acesso ao endpoint |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Submeter `GET /api/health` | A API deve responder |
| Passo 2 | Verificar o código HTTP retornado | A resposta deve retornar HTTP 200 |
| Passo 3 | Verificar o corpo da resposta | A resposta deve conter conteúdo |
| Passo 4 | Executar o smoke test K6 | A taxa de falha deve ser inferior a 1% |

| Pós-Condições | Nenhum dado da aplicação deve ser alterado |
|---|---|

**Resultado da execução:** Passou — 5 requisições, 0% de falhas e p95 de 10,26 ms.

---

## 11. Documentação Swagger

### CT-DOCS-001 — Acessar documentação da API

| ID | CT-DOCS-001 |
|---|---|
| **Título** | Validar acesso à documentação Swagger |
| **Prioridade** | Baixa |
| **Rastreabilidade** | RN-008 — Documentação da API |
| **Pré-Condições** | - API em execução<br>- Navegador disponível |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar `http://localhost:3000/api/docs` | A página Swagger UI deve ser carregada |
| Passo 2 | Verificar o título da API | O título QA Review AI API deve ser apresentado |
| Passo 3 | Verificar a lista de endpoints | As rotas documentadas devem ser exibidas |
| Passo 4 | Expandir um endpoint | Parâmetros, corpo e respostas devem ser apresentados |
| Passo 5 | Verificar a opção de autorização | O Swagger deve permitir informar o token nas rotas protegidas |

| Pós-Condições | Nenhuma alteração deve ocorrer na aplicação |
|---|---|

**Resultado da execução:** Passou.