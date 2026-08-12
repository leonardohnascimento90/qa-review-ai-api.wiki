# Relatório de Execução

## Identificação

- Projeto: QA Review AI API
- Ambiente: local
- Base da API: http://localhost:3000
- Swagger: http://localhost:3000/api/docs
- Ferramentas utilizadas: Swagger UI e K6
- Data da execução: 10 de agosto de 2026

## Resumo da execução

Foram executados testes manuais no Swagger, testes automatizados com Mocha e um teste de performance smoke com K6.

Resultados registrados:

- login válido aprovado;
- login inválido rejeitado corretamente;
- autorização do Swagger concluída;
- consulta paginada de usuários executada;
- health check aprovado;
- exposição de `passwordHash` identificada no retorno de usuários;
- 23 testes automatizados aprovados;
- teste K6 aprovado.

## Testes manuais

| Caso | Endpoint | Resultado |
|---|---|---|
| Login válido | `POST /api/auth/login` | Passou |
| Login inválido | `POST /api/auth/login` | Passou |
| Autorizar Swagger | Autorização JWT | Passou |
| Consultar usuários | `GET /api/users` | Passou com ressalva |
| Acessar documentação | `GET /api/docs` | Passou |

- Evidência do cadastro de usuário: [Postman — HTTP 201](https://github.com/leonardohnascimento90/qa-review-ai-api/blob/main/qa/evidence/evidence-postman-user-created.png.png)

## Resultado da consulta de usuários

A requisição utilizada foi:

- endpoint: `GET /api/users`;
- página: 1;
- limite: 10;
- código HTTP: 200.

A resposta apresentou paginação com os campos:

- `page`;
- `limit`;
- `total`;
- `items`.

Foi identificado que os itens retornados também incluem o campo sensível `passwordHash`.

Esse comportamento está registrado como BUG-001 na página [7 — Reporte de Defeitos](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/7-Reporte-de-Defeitos).

## Teste K6 — Health Smoke

### Script executado

`performance/health-smoke.js`

### Endpoint testado

`GET /api/health`

### Configuração

- usuários virtuais: 1;
- iterações: 5;
- duração: aproximadamente 0,1 segundo;
- threshold de falhas: menor que 1%;
- threshold de p95: menor que 1000 ms.

### Resultado

- requisições: 5;
- falhas HTTP: 0%;
- checks executados: 10;
- checks aprovados: 10;
- checks reprovados: 0;
- média de duração: 3,71 ms;
- p95 de duração: 10,26 ms;
- p90 de duração: 8,75 ms;
- máxima duração observada: 11,76 ms.

### Checks aprovados

- health responde HTTP 200;
- health retorna conteúdo.

### Status

Aprovado.

## Testes automatizados

### Comando executado

`npm test`

### Resultado

- testes aprovados: 23;
- testes reprovados: 0;
- tempo total: 698 ms.

### Cobertura registrada

- Statements: 74,11%;
- Branches: 67,35%;
- Functions: 66,12%;
- Lines: 73,16%.

## Falhas e defeitos

### BUG-001 — Exposição de `passwordHash`

- endpoint: `GET /api/users`;
- status: aberto;
- severidade: S2 — Alta;
- impacto: informação sensível retornada ao cliente;
- página relacionada: [7 — Reporte de Defeitos](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/7-Reporte-de-Defeitos).

## Limitações da execução

Nesta rodada, nem todos os endpoints foram exercitados manualmente pelo Swagger.

Os testes automatizados cobriram autenticação, criação e consulta de análises, severidades, usuários, regras de autorização, validações e classificação de severidade.

Ainda não foram executados manualmente nesta rodada:

- teste K6 de carga;
- edição de severidade pelo Swagger;
- consulta de análise por ID pelo Swagger;
- cenários manuais com diferentes combinações de perfis.

## Conclusão

A API respondeu corretamente aos cenários de login executados, aos testes automatizados e ao teste de smoke do health check.

A consulta de usuários funcionou e retornou paginação, mas apresentou exposição de informação sensível.

A execução geral é considerada:

- funcionalmente parcial;
- com 23 testes automatizados aprovados;
- com smoke test de performance aprovado;
- com um defeito de segurança aberto;
- dependente da execução manual dos cenários ainda não cobertos.