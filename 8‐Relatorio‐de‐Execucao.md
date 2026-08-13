# Relatório de Execução de Testes

**Baseado na ISO-29119-3.**

## 1. Identificação

| Campo | Informação |
|---|---|
| Projeto | QA Review AI API |
| Testador | Leonardo Nascimento |
| Ambiente | Local |
| Base da API | http://localhost:3000 |
| Documentação | http://localhost:3000/api/docs |
| Ferramentas | Swagger UI, Postman, Mocha, Supertest e K6 |
| Período da execução | Agosto de 2026 |
| Escopo | API REST |

## 2. Objetivo

Registrar os resultados da execução dos testes definidos no Plano de Testes, relacionando os casos de teste, os resultados observados, as evidências e os defeitos identificados.

## 3. Resumo da execução

| Indicador | Resultado |
|---|---:|
| Casos de teste planejados | 15 |
| Casos aprovados | 9 |
| Casos reprovados | 0 |
| Casos pendentes | 6 |
| Defeitos encontrados | 1 |
| Testes automatizados aprovados | 23 |
| Testes automatizados reprovados | 0 |

## 4. Execução dos casos de teste

| ID | Caso de teste | Resultado | Código HTTP | Evidência ou observação |
|---|---|---|---:|---|
| CT-AUTH-001 | Login com credenciais válidas | Passou | 200 | Swagger UI e Postman |
| CT-AUTH-002 | Login com credenciais inválidas | Passou | 401 | Swagger UI |
| CT-AUTH-003 | Autorizar acesso às rotas protegidas | Passou | — | Autorização JWT concluída |
| CT-AUTH-004 | Acesso a rota protegida sem token | Pendente | — | Ainda não executado |
| CT-USER-001 | Consulta paginada de usuários | Passou com ressalva | 200 | BUG-001 identificado |
| CT-USER-002 | Cadastro de usuário válido | Passou | 201 | Execução no Postman |
| CT-BUG-001 | Criar análise de bug com dados válidos | Passou | 201 | Execução no Postman |
| CT-BUG-002 | Consultar análises de bug | Passou | 200 | Execução no Postman |
| CT-BUG-003 | Consultar análise por ID válido | Passou | 200 | Execução no Postman |
| CT-BUG-004 | Consultar análise com ID inexistente | Pendente | — | Ainda não executado |
| CT-SEV-001 | Consultar critérios de severidade | Passou | 200 | Execução no Postman |
| CT-SEV-002 | Cadastrar critério de severidade | Pendente | — | Ainda não executado |
| CT-SEV-003 | Editar critério de severidade | Pendente | — | Ainda não executado |
| CT-HEALTH-001 | Verificar disponibilidade da API | Passou | 200 | Swagger UI e K6 |
| CT-DOCS-001 | Acessar documentação Swagger | Passou | — | Swagger UI carregado |

## 5. Testes automatizados

### Comando executado

`npm test`

### Resultado

| Indicador | Resultado |
|---|---:|
| Testes aprovados | 23 |
| Testes reprovados | 0 |
| Tempo total | 698 ms |

### Cobertura

| Métrica | Resultado |
|---|---:|
| Statements | 74,11% |
| Branches | 67,35% |
| Functions | 66,12% |
| Lines | 73,16% |

## 6. Teste de performance

### Cenário

Smoke test do endpoint `GET /api/health`.

### Resultado

| Indicador | Resultado |
|---|---:|
| Requisições | 5 |
| Falhas HTTP | 0% |
| Checks executados | 10 |
| Checks aprovados | 10 |
| Checks reprovados | 0 |
| Duração média | 3,71 ms |
| p95 | 10,26 ms |
| p90 | 8,75 ms |
| Maior duração observada | 11,76 ms |

### Status

Aprovado.

## 7. Defeitos identificados

| ID | Título | Severidade | Prioridade | Status |
|---|---|---|---|---|
| BUG-001 | Endpoint de usuários expõe `passwordHash` | S2 — Alta | Alta | Aberto |

## 8. Limitações da execução

Ainda não foram executados:

- acesso a rota protegida sem token;
- consulta de análise com ID inexistente;
- cadastro de critério de severidade;
- edição de critério de severidade;
- teste K6 de carga;
- combinações adicionais de perfis e permissões.

## 9. Conclusão

A execução confirmou o funcionamento dos principais fluxos de autenticação, usuários, análises de bugs, severidades, documentação e health check.

Os testes automatizados e o smoke test de performance foram aprovados.

A consulta de usuários apresentou exposição do campo `passwordHash`, registrada como BUG-001, com severidade S2 — Alta e status Aberto.

A execução é considerada parcialmente concluída, pois ainda existem cenários pendentes de validação manual.