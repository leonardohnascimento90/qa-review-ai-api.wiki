# Plano de Testes — QA Review AI API

**Baseado na ISO/IEC/IEEE 29119-3:2021.**

## 1. Épico e estimativa geral de esforço em testes

**Épico:** API REST para revisão, padronização e classificação de relatos de bugs.

O projeto contempla uma API desenvolvida em Node.js e Express, com autenticação JWT, controle de acesso por perfil, gerenciamento de usuários, criação e consulta de análises de bugs, critérios de severidade, documentação Swagger e testes de performance com K6.

**Estimativa geral de esforço em testes:** três noites de trabalho, distribuídas entre planejamento, documentação, execução manual, automação, performance e registro de evidências.

## 2. Funcionalidades e estimativa de esforço em testes

<table>
  <thead>
    <tr>
      <th>Módulo</th>
      <th>Funcionalidades</th>
      <th>Estimativa</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Autenticação</td>
      <td>Login com credenciais válidas e inválidas; geração de token JWT</td>
      <td>Média</td>
    </tr>
    <tr>
      <td>Usuários</td>
      <td>Cadastro e consulta paginada de usuários</td>
      <td>Média</td>
    </tr>
    <tr>
      <td>Análises de bugs</td>
      <td>Criação, consulta em lista e consulta por identificador</td>
      <td>Alta</td>
    </tr>
    <tr>
      <td>Severidades</td>
      <td>Consulta, cadastro e edição de critérios de severidade</td>
      <td>Alta</td>
    </tr>
    <tr>
      <td>Health check</td>
      <td>Verificação de disponibilidade do serviço</td>
      <td>Baixa</td>
    </tr>
    <tr>
      <td>Documentação</td>
      <td>Acesso à documentação Swagger da API</td>
      <td>Baixa</td>
    </tr>
    <tr>
      <td>Performance</td>
      <td>Teste de smoke com K6 e avaliação de latência</td>
      <td>Média</td>
    </tr>
  </tbody>
</table>

## 3. Condições de teste e camadas

### Autenticação

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Condição</th>
      <th>Resultado Esperado</th>
      <th>Camada</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CT-AUTH-001</td>
      <td>Login com credenciais válidas</td>
      <td>HTTP 200, token JWT e dados do usuário retornados</td>
      <td>API</td>
    </tr>
    <tr>
      <td>CT-AUTH-002</td>
      <td>Login com credenciais inválidas</td>
      <td>HTTP 401 e credenciais rejeitadas</td>
      <td>API</td>
    </tr>
    <tr>
      <td>CT-AUTH-003</td>
      <td>Acessar rota protegida sem token</td>
      <td>Acesso negado conforme regra de autenticação</td>
      <td>API</td>
    </tr>
    <tr>
      <td>CT-AUTH-004</td>
      <td>Acessar rota protegida com token inválido</td>
      <td>Acesso negado conforme regra de autenticação</td>
      <td>API</td>
    </tr>
  </tbody>
</table>

### Usuários

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Condição</th>
      <th>Resultado Esperado</th>
      <th>Camada</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CT-USER-001</td>
      <td>Cadastrar usuário com dados válidos</td>
      <td>HTTP 201 e usuário criado conforme contrato</td>
      <td>API</td>
    </tr>
    <tr>
      <td>CT-USER-002</td>
      <td>Consultar usuários autenticado</td>
      <td>HTTP 200 e resposta paginada</td>
      <td>API</td>
    </tr>
    <tr>
      <td>CT-USER-003</td>
      <td>Verificar campos retornados na consulta</td>
      <td>Dados necessários retornados sem informações sensíveis</td>
      <td>API</td>
    </tr>
  </tbody>
</table>

### Análises de bugs

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Condição</th>
      <th>Resultado Esperado</th>
      <th>Camada</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CT-BUG-001</td>
      <td>Criar análise com dados válidos</td>
      <td>HTTP 201 e análise criada conforme contrato</td>
      <td>API</td>
    </tr>
    <tr>
      <td>CT-BUG-002</td>
      <td>Consultar análises de bugs</td>
      <td>HTTP 200 e lista de análises retornada</td>
      <td>API</td>
    </tr>
    <tr>
      <td>CT-BUG-003</td>
      <td>Consultar análise por identificador válido</td>
      <td>HTTP 200 e análise correspondente retornada</td>
      <td>API</td>
    </tr>
    <tr>
      <td>CT-BUG-004</td>
      <td>Criar análise com dados obrigatórios ausentes</td>
      <td>Erro de validação conforme contrato</td>
      <td>API</td>
    </tr>
    <tr>
      <td>CT-BUG-005</td>
      <td>Consultar análise com identificador inexistente</td>
      <td>Erro documentado sem exposição de stack trace</td>
      <td>API</td>
    </tr>
  </tbody>
</table>

### Severidades

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Condição</th>
      <th>Resultado Esperado</th>
      <th>Camada</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CT-SEV-001</td>
      <td>Consultar critérios de severidade</td>
      <td>HTTP 200 e critérios retornados conforme contrato</td>
      <td>API</td>
    </tr>
    <tr>
      <td>CT-SEV-002</td>
      <td>Cadastrar critério de severidade</td>
      <td>Critério criado conforme permissão e contrato</td>
      <td>API</td>
    </tr>
    <tr>
      <td>CT-SEV-003</td>
      <td>Editar critério de severidade</td>
      <td>Critério atualizado conforme contrato</td>
      <td>API</td>
    </tr>
  </tbody>
</table>

### Health check e documentação

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Condição</th>
      <th>Resultado Esperado</th>
      <th>Camada</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CT-HEALTH-001</td>
      <td>Consultar health check</td>
      <td>HTTP 200 e conteúdo retornado</td>
      <td>API</td>
    </tr>
    <tr>
      <td>CT-DOCS-001</td>
      <td>Acessar documentação Swagger</td>
      <td>Swagger UI carregado corretamente</td>
      <td>API</td>
    </tr>
  </tbody>
</table>

## 4. Missões de teste exploratório

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Módulo</th>
      <th>Missão</th>
      <th>Referência</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>EXP-001</td>
      <td>Autenticação e usuários</td>
      <td>Explorar login, autorização JWT e consulta de usuários pelo Swagger UI</td>
      <td>Relatório de Sessão EXP-001</td>
    </tr>
    <tr>
      <td>EXP-002</td>
      <td>Usuários</td>
      <td>Explorar cadastro e consulta de usuários pelo Postman</td>
      <td>Relatório de Sessão EXP-002</td>
    </tr>
    <tr>
      <td>EXP-003</td>
      <td>Análises de bugs</td>
      <td>Explorar criação, consulta em lista e consulta por identificador</td>
      <td>Relatório de Sessão EXP-003</td>
    </tr>
  </tbody>
</table>

As sessões exploratórias são inspiradas no artigo de John Bach sobre Session-Based Test Management (2001).

## 5. Testes não funcionais

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Condição</th>
      <th>Resultado Esperado</th>
      <th>Camada</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>NF-001</td>
      <td>Executar smoke test no endpoint de health</td>
      <td>0% de falhas e p95 inferior a 1000 ms</td>
      <td>API</td>
    </tr>
    <tr>
      <td>NF-002</td>
      <td>Executar teste de carga</td>
      <td>A registrar após execução</td>
      <td>API</td>
    </tr>
    <tr>
      <td>NF-003</td>
      <td>Executar teste de estresse</td>
      <td>A registrar após execução</td>
      <td>API</td>
    </tr>
  </tbody>
</table>

O teste NF-001 foi executado com K6 no script `performance/health-smoke.js`.

Resultado registrado:

- 5 requisições;
- 0% de falhas HTTP;
- 10 checks executados;
- 10 checks aprovados;
- p95 de 10,26 ms.

Os testes de carga e estresse ainda não foram executados.

## 6. Automação de testes

A API possui testes automatizados utilizando Mocha, Chai, Supertest e NYC.

<table>
  <thead>
    <tr>
      <th>Item</th>
      <th>Resultado</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Testes automatizados</td>
      <td>23 testes aprovados</td>
    </tr>
    <tr>
      <td>Testes reprovados</td>
      <td>0</td>
    </tr>
    <tr>
      <td>Statements</td>
      <td>74,11%</td>
    </tr>
    <tr>
      <td>Branches</td>
      <td>67,35%</td>
    </tr>
    <tr>
      <td>Functions</td>
      <td>66,12%</td>
    </tr>
    <tr>
      <td>Lines</td>
      <td>73,16%</td>
    </tr>
  </tbody>
</table>

A automação de performance utiliza Grafana K6, versão 2.1.0, com execução local.

## 7. Mapeamento dos dados de teste

<table>
  <thead>
    <tr>
      <th>Dado</th>
      <th>Tipo</th>
      <th>Utilização</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Usuário administrador</td>
      <td>Dado de teste fixo</td>
      <td>Login, autorização e consulta de usuários</td>
      <td>Disponível localmente</td>
    </tr>
    <tr>
      <td>Usuário analista</td>
      <td>Dado de teste fixo</td>
      <td>Validação de perfil e permissões</td>
      <td>Disponível localmente</td>
    </tr>
    <tr>
      <td>Token JWT</td>
      <td>Dado gerado dinamicamente</td>
      <td>Acesso às rotas protegidas</td>
      <td>Gerado durante o login</td>
    </tr>
    <tr>
      <td>Relato de bug válido</td>
      <td>Payload de teste</td>
      <td>Criação de análise de bug</td>
      <td>Disponível no Postman</td>
    </tr>
    <tr>
      <td>Critérios de severidade</td>
      <td>Dados da aplicação</td>
      <td>Classificação e consulta de severidade</td>
      <td>Disponível localmente</td>
    </tr>
  </tbody>
</table>

Os dados são mantidos em memória pela aplicação e podem ser perdidos quando o processo é reiniciado.

## 8. Defeitos conhecidos

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>Descrição</th>
      <th>Severidade</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>BUG-001</td>
      <td>O endpoint GET /api/users retorna o campo passwordHash na resposta</td>
      <td>S2 — Alta</td>
      <td>Aberto</td>
    </tr>
  </tbody>
</table>

O defeito está documentado na página de Reporte de Defeitos e foi identificado durante a consulta de usuários no Swagger UI.

## 9. Critérios, riscos e limitações

### Critérios de entrada

- API instalada e iniciada localmente;
- documentação Swagger disponível;
- dados de teste disponíveis;
- usuário autenticado quando necessário;
- ambiente preparado para execução dos testes.

### Critérios de saída

- casos prioritários executados;
- resultados registrados;
- defeitos documentados;
- evidências armazenadas;
- testes automatizados executados;
- relatório de execução atualizado.

### Riscos

- dados armazenados em memória são perdidos ao reiniciar a aplicação;
- resultados podem variar conforme o estado dos dados locais;
- o modo real da IA depende de configuração externa;
- a exposição de `passwordHash` representa risco de segurança;
- testes de carga e estresse ainda não foram executados.

### Limitações

- a documentação está concentrada na API;
- o front-end não faz parte do escopo;
- não existe ainda persistência em banco de dados;
- nem todos os cenários negativos foram executados manualmente;
- testes de carga e estresse permanecem pendentes.

### Conclusão

O plano contempla os principais módulos da QA Review AI API, suas condições de teste, camadas, missões exploratórias, automação, performance, dados de teste e defeitos conhecidos.

Os resultados executados serão atualizados conforme novos testes forem realizados. Nenhum cenário pendente deve ser apresentado como aprovado.