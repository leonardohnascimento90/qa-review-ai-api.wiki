# QA Review AI API

## Sobre o projeto

A QA Review AI API é uma API REST desenvolvida para apoiar a análise e a triagem de relatos de bugs.

O sistema utiliza inteligência artificial para sugerir:

- severidade do defeito;
- informações ausentes;
- resultado esperado;
- classificação entre S1 e S4.

O projeto também demonstra práticas de Engenharia de Qualidade aplicadas ao desenvolvimento de APIs.

## Objetivo

Este projeto tem como objetivo demonstrar:

- análise de requisitos;
- definição de estratégia e plano de testes;
- criação de casos de teste;
- testes exploratórios;
- automação de testes de API;
- testes de performance com K6;
- documentação Swagger;
- autenticação JWT;
- autorização por perfis;
- registro e análise de defeitos;
- execução de testes em pipeline CI.

## Escopo

Esta documentação contempla somente a API.

O front-end complementar será tratado futuramente em um projeto separado.

## Tecnologias

- Node.js
- Express
- JWT
- Swagger/OpenAPI
- IA em modo mock e real
- Testes automatizados
- Postman
- K6
- GitHub Actions
- Markdown

## Perfis de acesso

### Administrador

Possui acesso às operações administrativas e ao gerenciamento de usuários.

### Analista

Pode utilizar as funcionalidades de análise de relatos, mas não possui permissões administrativas.

## Severidades

A API trabalha com quatro níveis de severidade:

- **S1 — Crítica**
- **S2 — Alta**
- **S3 — Média**
- **S4 — Baixa**

## Indicadores atuais

- 23 testes automatizados passando;
- Statements: 74,11%;
- Branches: 67,35%;
- Functions: 66,12%;
- Lines: 73,16%.

Esses indicadores representam a baseline atual do projeto.

## Documentação

- [[1-Requisitos-e-Regras-de-Negocio]]
- [[2-Arquitetura-e-Contrato-da-API]]
- [[3-Estrategia-de-Teste]]
- [[4-Plano-de-Teste]]
- [[5-Casos-de-Teste]]
- [[6-Testes-Exploratorios]]
- [[7-Reporte-de-Defeitos]]
- [[8-Relatorio-de-Execucao]]
- [[9-Automacao-e-Performance]]

## Links

- [Repositório da API](https://github.com/leonardohnascimento90/qa-review-ai-api)
- Swagger local: `http://localhost:3000/docs`

## Status

Em desenvolvimento e documentação.

## Autor

Leonardo Nascimento