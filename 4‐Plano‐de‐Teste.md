# Plano de Testes

**Baseado na ISO/IEC/IEEE 29119-3:2021 — Test Documentation.**

## 1. Identificação

- Projeto: QA Review AI API
- Tipo de sistema: API REST
- Tecnologia principal: Node.js e Express
- Ambiente principal: local
- Base da API: http://localhost:3000
- Documentação da API: http://localhost:3000/api/docs
- Responsável pelos testes: Leonardo Nascimento
- Escopo: API REST
- Front-end: fora do escopo desta entrega

## 2. Objetivo

Definir a abordagem, o escopo, os recursos e os critérios utilizados para verificar a qualidade da QA Review AI API.

O plano orienta a execução de testes manuais, automatizados, exploratórios e de performance, mantendo rastreabilidade entre requisitos, casos de teste, resultados, evidências e defeitos.

## 3. Escopo do produto

A API oferece funcionalidades para:

- autenticação de usuários;
- autorização por perfil;
- cadastro de usuários;
- consulta paginada de usuários;
- criação de análises de relatos de bugs;
- consulta de análises de bugs;
- consulta de análise por identificador;
- consulta de critérios de severidade;
- cadastro de critérios de severidade;
- edição de critérios de severidade;
- health check;
- documentação Swagger.

## 4. Fora do escopo

Não fazem parte deste plano:

- testes do front-end;
- integração com Jira;
- integração com Azure DevOps;
- persistência em banco de dados externo;
- testes de produção;
- validação de provedores externos de inteligência artificial em ambiente produtivo.

## 5. Referências

- Requisitos e regras de negócio definidos para a QA Review AI API;
- Contrato da API documentado no Swagger;
- Código-fonte e testes automatizados do projeto;
- Coleção Postman versionada no repositório;
- ISO/IEC/IEEE 29119-3:2021 — Test Documentation.

## 6. Estratégia de testes

A estratégia combina diferentes abordagens para avaliar o comportamento funcional, técnico e operacional da API.

### 6.1 Testes manuais

Serão executados pelo Swagger UI e pelo Postman.

O objetivo é verificar:

- códigos HTTP;
- autenticação;
- autorização;
- validação de dados;
- estrutura das respostas;
- mensagens de erro;
- paginação;
- consistência dos dados;
- exposição indevida de informações sensíveis.

### 6.2 Testes automatizados

Os testes automatizados existentes utilizam:

- Mocha para execução;
- Chai para asserções;
- Supertest para requisições HTTP;
- NYC para cobertura de código.

Comando principal:

npm test

### 6.3 Testes exploratórios

Os testes exploratórios serão registrados em relatórios de sessão.

Cada sessão deverá possuir:

- data e hora;
- testador;
- módulo avaliado;
- objetivo ou Test Charter;
- heurística utilizada, quando aplicável;
- duração;
- informações observadas;
- riscos identificados;
- defeitos encontrados;
- perguntas geradas durante a exploração.

Os relatórios de sessão serão **inspirados no artigo de John Bach sobre Session-Based Test Management (2001)**.

### 6.4 Testes de performance

Será utilizado o Grafana K6 para testes de performance.

O primeiro cenário implementado é um smoke test do endpoint:

GET /api/health

O teste verifica:

- resposta HTTP 200;
- presença de conteúdo;
- taxa de falha inferior a 1%;
- p95 de duração inferior a 1000 ms.

### 6.5 Testes de segurança

Serão observados principalmente:

- proteção de rotas;
- exigência de token JWT;
- permissões por perfil;
- rejeição de credenciais inválidas;
- ausência de dados sensíveis nas respostas;
- exposição indevida de passwordHash.

## 7. Níveis de teste

Serão considerados os seguintes níveis:

### 7.1 Testes unitários

Avaliam funções e serviços isoladamente.

### 7.2 Testes de integração

Avaliam a interação entre rotas, controladores, serviços, validadores e repositórios.

### 7.3 Testes de API

Avaliam os endpoints por meio de requisições HTTP e validação das respostas.

### 7.4 Testes de sistema

Avaliam o comportamento da API como um conjunto, considerando autenticação, regras de negócio, respostas e permissões.

## 8. Tipos de teste

Serão utilizados:

- testes positivos;
- testes negativos;
- testes de validação;
- testes de autorização;
- testes de regressão;
- testes exploratórios;
- testes de smoke;
- testes de performance;
- testes de segurança relacionados à exposição de dados.

## 9. Ferramentas

- Swagger UI;
- Postman;
- Mocha;
- Chai;
- Supertest;
- NYC;
- Grafana K6;
- GitHub Actions;
- GitHub Issues;
- GitHub Projects;
- GitHub Wiki.

## 10. Ambiente de teste

- Sistema operacional: Windows;
- execução local;
- API executada na porta 3000;
- documentação acessada pelo Swagger UI;
- dados mantidos em memória;
- autenticação realizada com JWT;
- IA executada preferencialmente em modo mock para permitir resultados previsíveis.

## 11. Dados e perfis de teste

Os testes utilizam os perfis existentes na aplicação:

- Administrador;
- Analista de QA.

Os dados de teste devem ser fictícios ou próprios do ambiente local.

Tokens, senhas, passwordHash e quaisquer outros dados sensíveis não devem ser publicados nas evidências ou na documentação do repositório.

## 12. Critérios de entrada

A execução dos testes poderá começar quando:

- a API estiver iniciada;
- o endpoint de health check estiver disponível;
- o Swagger estiver acessível;
- as credenciais de teste estiverem disponíveis;
- os casos de teste estiverem definidos;
- o ambiente estiver preparado;
- as ferramentas necessárias estiverem instaladas.

## 13. Critérios de saída

A rodada de testes poderá ser encerrada quando:

- os casos planejados forem executados ou formalmente marcados como pendentes;
- os resultados forem registrados;
- os defeitos forem documentados;
- as evidências relevantes forem armazenadas de forma sanitizada;
- os testes automatizados forem executados;
- os resultados de performance forem registrados;
- as limitações da rodada forem descritas.

## 14. Riscos

### Risco 1 — Exposição de informações sensíveis

O retorno de passwordHash na consulta de usuários representa risco de segurança e deve ser acompanhado como defeito.

### Risco 2 — Dados armazenados em memória

Os dados podem ser perdidos quando a API é reiniciada, afetando a repetição de alguns cenários.

### Risco 3 — Dependência de serviço externo de IA

O modo real da IA pode depender de chave e disponibilidade de provedor externo.

### Risco 4 — Execução parcial dos endpoints

Enquanto todos os endpoints não forem executados manualmente, a cobertura funcional permanecerá parcial.

## 15. Rastreabilidade

A rastreabilidade será mantida por meio da relação entre:

- requisitos;
- endpoints;
- casos de teste;
- resultados de execução;
- evidências;
- defeitos;
- Issues;
- cards do GitHub Project.

Exemplo:

RF-004 — Gerenciamento de usuários  
CT-003 — Consulta de usuários autenticada  
BUG-001 — Exposição de passwordHash

## 16. Situação atual

Até o momento, foram registrados:

- 23 testes automatizados aprovados;
- cobertura de Statements de 74,11%;
- cobertura de Branches de 67,35%;
- cobertura de Functions de 66,12%;
- cobertura de Lines de 73,16%;
- smoke test K6 aprovado;
- validações manuais realizadas no Swagger e no Postman;
- BUG-001 aberto para exposição de passwordHash.

Ainda existem cenários manuais pendentes, incluindo:

- cadastro de severidade;
- edição de severidade;
- validações adicionais de análises;
- cenários com diferentes perfis;
- teste K6 de carga.

## 17. Organização do acompanhamento

O andamento dos testes será controlado no GitHub Project, utilizando os status:

- A fazer;
- Em execução;
- Em debug;
- Concluído.

Um caso somente deve ser movido para Concluído quando houver resultado registrado e evidência suficiente para justificar a situação.

## 18. Observação

Este plano foi adaptado ao escopo real da QA Review AI API e poderá ser atualizado conforme novos cenários forem executados, novos riscos forem identificados ou requisitos forem alterados.