# QA Review AI API

## Sobre o projeto

A QA Review AI API é uma API REST desenvolvida em Node.js e Express para apoiar a revisão, padronização e classificação de relatos de bugs.

A aplicação utiliza autenticação JWT, controle de acesso por perfil, critérios de severidade e inteligência artificial em modo mock ou real.

Este projeto foi estruturado como um portfólio de práticas de Engenharia de Qualidade aplicadas ao desenvolvimento e aos testes de APIs.

## Objetivo

Demonstrar a aplicação prática de:

- análise de requisitos;
- definição de estratégia e plano de testes;
- elaboração de casos de teste;
- testes exploratórios;
- testes automatizados;
- testes de API com Swagger e Postman;
- testes de performance com K6;
- registro e acompanhamento de defeitos;
- documentação baseada na ISO/IEC/IEEE 29119-3:2021.

## Escopo

O escopo desta entrega contempla somente a API.

Estão incluídos:

- autenticação com JWT;
- perfis Administrador e Analista;
- cadastro e consulta de usuários;
- criação e consulta de análises de bugs;
- critérios de severidade;
- health check;
- documentação Swagger;
- testes automatizados;
- testes exploratórios;
- testes de performance;
- evidências e relatórios de execução.

O front-end complementar não faz parte do escopo desta entrega.

## Tecnologias

- Node.js;
- Express;
- JWT;
- bcrypt;
- Swagger UI;
- Mocha;
- Chai;
- Supertest;
- NYC;
- Postman;
- Grafana K6;
- GitHub Actions.

## Resultados atuais

- 23 testes automatizados aprovados;
- cobertura de Statements: 74,11%;
- cobertura de Branches: 67,35%;
- cobertura de Functions: 66,12%;
- cobertura de Lines: 73,16%;
- teste K6 de smoke aprovado;
- 0% de falhas no teste de health check;
- p95 de 10,26 ms no teste executado;
- BUG-001 registrado e mantido em aberto.

## Documentação

### Produto

- [[Requisitos e Regras de Negócio](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/1%E2%80%90Requisitos%E2%80%90e%E2%80%90Regras%E2%80%90de%E2%80%90Negocio)](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/1%E2%80%90Requisitos%E2%80%90e%E2%80%90Regras%E2%80%90de%E2%80%90Negocio)
- [[Arquitetura e Contrato da API](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/2%E2%80%90Arquitetura%E2%80%90e%E2%80%90Contrato%E2%80%90da%E2%80%90API)](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/2%E2%80%90Arquitetura%E2%80%90e%E2%80%90Contrato%E2%80%90da%E2%80%90API)

### Planejamento de testes

- [[Estratégia de Testes](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/3%E2%80%90Estrategia%E2%80%90de%E2%80%90Teste)](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/3%E2%80%90Estrategia%E2%80%90de%E2%80%90Teste)
- [[Plano de Testes](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/4%E2%80%90Plano%E2%80%90de%E2%80%90Teste)](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/4%E2%80%90Plano%E2%80%90de%E2%80%90Teste)
- [[Casos de Teste](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/5%E2%80%90Casos%E2%80%90de%E2%80%90Teste)](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/5%E2%80%90Casos%E2%80%90de%E2%80%90Teste)

### Execução e resultados

- [[Testes Exploratórios](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/6%E2%80%90Testes%E2%80%90Exploratorios)](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/6%E2%80%90Testes%E2%80%90Exploratorios)
- [[Reporte de Defeitos](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/7%E2%80%90Reporte%E2%80%90de%E2%80%90Defeitos)](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/7%E2%80%90Reporte%E2%80%90de%E2%80%90Defeitos)
- [[Relatório de Execução](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/8%E2%80%90Relatorio%E2%80%90de%E2%80%90Execucao)](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/8%E2%80%90Relatorio%E2%80%90de%E2%80%90Execucao)
- [[Automação e Performance](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/9%E2%80%90Automacao%E2%80%90e%E2%80%90Performance)](https://github.com/leonardohnascimento90/qa-review-ai-api/wiki/9%E2%80%90Automacao%E2%80%90e%E2%80%90Performance)

## Links

- [[Repositório da API](https://github.com/leonardohnascimento90/qa-review-ai-api)](https://github.com/leonardohnascimento90/qa-review-ai-api)
- [[Documentação Swagger local](http://localhost:3000/api/docs)](http://localhost:3000/api/docs)
- [[GitHub Projects](https://github.com/leonardohnascimento90/qa-review-ai-api/projects)](https://github.com/leonardohnascimento90/qa-review-ai-api/projects)

## Observações

A documentação apresenta o estado atual do projeto e diferencia funcionalidades executadas, pendentes e planejadas.

Resultados ainda não executados não são apresentados como aprovados.

A API utiliza armazenamento em memória. Por isso, os dados podem ser perdidos quando o processo é reiniciado.