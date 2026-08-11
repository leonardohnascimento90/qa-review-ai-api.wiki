# Automação e Performance

## Objetivo

Registrar as ferramentas de automação utilizadas no projeto e os resultados reais dos testes de performance executados.

## Automação existente

A API possui testes automatizados configurados no projeto por meio dos scripts definidos no `package.json`.

Os comandos disponíveis devem ser confirmados diretamente no repositório antes de serem registrados como resultado.

Até o momento, a automação de performance foi realizada com K6.

## Resultado da automação funcional

Comando executado:

`npm test`

Resultado real:

- 23 testes aprovados;
- 0 testes reprovados;
- tempo total: 698 ms.

Cobertura registrada:

- Statements: 74,11%;
- Branches: 67,35%;
- Functions: 66,12%;
- Lines: 73,16%.

A automação funcional foi executada com sucesso nesta rodada.

## Ferramenta utilizada

- Ferramenta: Grafana K6
- Versão instalada: 2.1.0
- Sistema operacional: Windows
- Execução: local
- Script: `performance/health-smoke.js`

## Teste de smoke

### Objetivo

Verificar rapidamente se o endpoint de health check está disponível e responde dentro do tempo esperado.

### Endpoint

`GET /api/health`

### Configuração

- usuários virtuais: 1;
- iterações: 5;
- threshold de falhas: menor que 1%;
- threshold de duração: p95 menor que 1000 ms.

### Checks

O script valida:

- resposta HTTP 200;
- presença de conteúdo na resposta.

### Resultado executado

- requisições: 5;
- falhas HTTP: 0%;
- checks executados: 10;
- checks aprovados: 10;
- checks reprovados: 0;
- média de duração: 3,71 ms;
- p95 de duração: 10,26 ms;
- p90 de duração: 8,75 ms;
- máxima duração observada: 11,76 ms.

### Status

Aprovado.

## Script utilizado

O teste está versionado no projeto em:

`performance/health-smoke.js`

O script utiliza:

- módulo HTTP do K6;
- função `check`;
- requisições para o endpoint real da API;
- thresholds de falha e duração.

## Comando de execução

Na raiz do projeto, com a API em execução:

`k6 run performance/health-smoke.js`

## Primeira tentativa

A primeira execução falhou porque a API não estava disponível na porta 3000.

Resultado observado:

- conexão recusada;
- 100% das requisições falharam;
- o teste foi executado novamente após iniciar a API.

Essa ocorrência não foi classificada como defeito do endpoint, pois a causa foi o ambiente parado.

## Limitações atuais

Ainda não foram executados:

- teste de carga;
- teste de estresse;
- teste de duração prolongada;
- teste K6 autenticado;
- teste K6 para análise de bugs;
- comparação entre diferentes níveis de usuários virtuais.

## Próximas evoluções

As próximas evoluções possíveis são:

- adicionar um teste K6 autenticado;
- testar `POST /api/bug-reviews`;
- aumentar gradualmente o número de usuários virtuais;
- registrar resultados de carga;
- comparar latência entre endpoints.

Essas evoluções só serão documentadas como concluídas depois de executadas.

## Conclusão

O projeto possui uma automação de performance real e reproduzível para o health check.

O teste de smoke foi aprovado com 0% de falhas e p95 de 10,26 ms.

Os demais testes de performance permanecem pendentes.