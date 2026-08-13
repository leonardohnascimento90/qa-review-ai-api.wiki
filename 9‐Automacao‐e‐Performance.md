# Automação e Performance

**Baseado na ISO-29119-3.**

## 1. Identificação

| Campo | Informação |
|---|---|
| Projeto | QA Review AI API |
| Testador | Leonardo Nascimento |
| Ambiente | Local |
| Sistema operacional | Windows |
| Ferramenta de automação | Mocha, Chai, Supertest e NYC |
| Ferramenta de performance | Grafana K6 |
| Script de performance | `performance/health-smoke.js` |
| API avaliada | QA Review AI API |
| Endpoint de performance | `GET /api/health` |

## 2. Objetivo

Registrar a execução dos testes automatizados e do teste de performance realizado na QA Review AI API.

A execução teve como objetivos:

- verificar o comportamento automatizado da API;
- medir a cobertura dos testes;
- confirmar a disponibilidade do endpoint de health check;
- verificar a taxa de falhas e o tempo de resposta do serviço.

## 3. Escopo

### 3.1 Automação

Foram considerados os testes automatizados existentes no projeto, abrangendo autenticação, usuários, análises de bugs, severidades, validações e regras de autorização.

### 3.2 Performance

Foi executado um teste de smoke no endpoint:

`GET /api/health`

O teste verifica se a API está disponível e responde dentro dos limites definidos.

## 4. Ferramentas e configuração

### 4.1 Testes automatizados

- Mocha: execução dos testes;
- Chai: validação das asserções;
- Supertest: requisições HTTP;
- NYC: medição de cobertura.

Comando executado:

`npm test`

### 4.2 Teste de performance

- Ferramenta: Grafana K6;
- versão utilizada: 2.1.0;
- usuários virtuais: 1;
- iterações: 5;
- execução: local.

Comando executado:

`k6 run performance/health-smoke.js`

## 5. Procedimento

### 5.1 Automação

1. Iniciar o projeto.
2. Instalar as dependências.
3. Executar o comando `npm test`.
4. Registrar a quantidade de testes aprovados e reprovados.
5. Registrar os indicadores de cobertura.

### 5.2 Performance

1. Iniciar a API localmente.
2. Confirmar que o serviço está disponível na porta 3000.
3. Executar o script `performance/health-smoke.js`.
4. Enviar cinco requisições para `GET /api/health`.
5. Validar o código HTTP e o conteúdo da resposta.
6. Verificar os thresholds de falha e duração.
7. Registrar os resultados obtidos.

## 6. Critérios de aprovação

### 6.1 Automação

A execução é aprovada quando:

- todos os testes automatizados forem concluídos;
- nenhum teste apresentar falha inesperada;
- os resultados forem registrados.

### 6.2 Performance

O smoke test é aprovado quando:

- a taxa de falha HTTP for inferior a 1%;
- o p95 de duração for inferior a 1000 ms;
- o endpoint retornar HTTP 200;
- a resposta possuir conteúdo.

## 7. Resultados dos testes automatizados

| Indicador | Resultado |
|---|---:|
| Testes executados | 23 |
| Testes aprovados | 23 |
| Testes reprovados | 0 |
| Resultado geral | Aprovado |

### 7.1 Cobertura

| Métrica | Resultado |
|---|---:|
| Statements | 74,11% |
| Branches | 67,35% |
| Functions | 66,12% |
| Lines | 73,16% |

## 8. Resultados do teste K6

| Indicador | Resultado |
|---|---:|
| Requisições | 5 |
| Falhas HTTP | 0% |
| Checks executados | 10 |
| Checks aprovados | 10 |
| Checks reprovados | 0 |
| Duração média | 3,71 ms |
| p90 | 8,75 ms |
| p95 | 10,26 ms |
| Maior duração observada | 11,76 ms |
| Resultado geral | Aprovado |

### 8.1 Checks realizados

| Check | Resultado |
|---|---|
| Health responde HTTP 200 | Aprovado |
| Health retorna conteúdo | Aprovado |

## 9. Ocorrência durante a execução

A primeira tentativa do teste K6 ocorreu com a API desligada.

O resultado foi:

- conexão recusada;
- 100% das requisições falharam;
- thresholds não atendidos.

Após iniciar a API, o teste foi executado novamente e apresentou resultado aprovado. Essa ocorrência foi classificada como condição do ambiente, não como defeito do endpoint.

## 10. Limitações

Ainda não foram executados:

- teste K6 de carga;
- teste K6 de estresse;
- teste de duração prolongada;
- teste K6 autenticado;
- teste K6 para criação de análise;
- comparação entre diferentes quantidades de usuários virtuais.

## 11. Evidências

- Script utilizado: `performance/health-smoke.js`;
- resultado do comando `npm test`;
- resultado do comando `k6 run performance/health-smoke.js`;
- registros de execução no GitHub Actions.

## 12. Conclusão

Os testes automatizados foram concluídos com 23 aprovações e nenhuma reprovação.

O teste de smoke do K6 também foi aprovado, com 0% de falhas HTTP e p95 de 10,26 ms.

Os resultados confirmam o comportamento esperado do endpoint de health check no ambiente local.

Os testes de carga, estresse, duração prolongada e autenticação permanecem pendentes para uma próxima rodada.