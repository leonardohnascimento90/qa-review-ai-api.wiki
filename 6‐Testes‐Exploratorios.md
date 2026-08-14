# Relatórios de Sessão Exploratória

**Inspirado no artigo de John Bach sobre Session-Based Test Management (2001).**

## 1. Objetivo

Registrar sessões de testes exploratórios realizadas na QA Review AI API.

Os relatórios devem documentar:

- objetivo da sessão;
- funcionalidade explorada;
- Test Charter;
- heurística utilizada;
- duração;
- informações observadas;
- riscos;
- defeitos;
- perguntas levantadas;
- evidências.

Nenhuma sessão será considerada executada sem registro real de data, horário, duração e resultado.

## 2. Convenções

As observações das sessões utilizam:

- `(I)` Informação observada;
- `(R)` Risco identificado;
- `(D)` Defeito encontrado;
- `(P)` Pergunta gerada durante a exploração.

## 3. Relatório de Sessões

### Sessão EXP-001 — Autenticação e autorização

Data e Hora do Início | Nome do Testador | Módulo
-- | -- | --
10 de agosto de 2026, aproximadamente 20:39 | Leonardo Nascimento | Autenticação e consulta de usuários

<p><strong><span>Test Charter:</span></strong><br><span>Explore os fluxos de autenticação e consulta de usuários pelo Swagger UI.</span></p><p><span>Com a API QA Review AI em ambiente local, utilizando o Swagger UI disponível em </span><code><span>http://localhost:3000/api/docs</span></code><span>.</span></p><p><span>Para descobrir se usuários válidos conseguem realizar login, autorizar o Swagger com um token JWT e consultar usuários sem exposição indevida de informações sensíveis.</span></p><p><strong><span>Tamanho da Sessão:</span></strong><br><span>Cerca de 30 minutos.</span></p><p><strong><span>Notas*:</span></strong></p><p><span>(I) Consegui realizar o login com credenciais válidas de administrador e a API retornou HTTP 200.</span></p><p><span>(I) A resposta do login apresentou um token JWT e os dados do usuário autenticado.</span></p><p><span>(I) Consegui autorizar o Swagger utilizando o token recebido.</span></p><p><span>(I) A consulta </span><code><span>GET /api/users</span></code><span> retornou HTTP 200 com os campos de paginação </span><code><span>page</span></code><span>, </span><code><span>limit</span></code><span>, </span><code><span>total</span></code><span> e </span><code><span>items</span></code><span>.</span></p><p><span>(I) A resposta apresentou usuários com os perfis </span><code><span>admin</span></code><span> e </span><code><span>analyst</span></code><span>.</span></p><p><span>(I) Os itens retornados pela consulta também apresentaram o campo </span><code><span>passwordHash</span></code><span>.</span></p><p><span>(R) A exposição de </span><code><span>passwordHash</span></code><span> pode representar risco de segurança, pois uma informação sensível está sendo enviada na resposta da API.</span></p><p><span>(R) A ausência de filtragem dos dados retornados pode permitir que informações internas sejam visualizadas por clientes da aplicação.</span></p><p><span>(*) Podem ser **(I)**nformações ou **(R)**iscos.</span></p><p><strong><span>Defeitos:</span></strong></p><p><strong><span>1.</span></strong><span> O endpoint </span><code><span>GET /api/users</span></code><span> retorna o campo </span><code><span>passwordHash</span></code><span> nos itens da resposta, embora esse campo não seja necessário para a consulta dos usuários.</span></p><p><span>Esse comportamento foi registrado como BUG-001, com severidade S2 — Alta e status Aberto.</span></p><p><strong><span>Perguntas:</span></strong></p><p><strong><span>1.</span></strong><span> O campo </span><code><span>passwordHash</span></code><span> deveria ser removido da resposta do endpoint </span><code><span>GET /api/users</span></code><span>?</span></p><p><strong><span>2.</span></strong><span> Existem outros endpoints que também podem estar retornando informações internas dos usuários?</span></p><p><strong><span>3.</span></strong><span> A resposta da consulta de usuários deveria utilizar um objeto específico para ocultar campos sensíveis?</span></p></body></html><!--EndFragment-->
</body>
</html>

---

### Sessão EXP-002 — Consulta e cadastro de usuários

#### Identificação

- ID: EXP-002
- Testador: Leonardo Nascimento
- Módulo: Usuários
- Status: Parcialmente explorada
- Data e hora de início: A registrar
- Duração: A registrar

#### Test Charter

Explorar o cadastro e a consulta de usuários, observando validações, permissões, paginação e exposição de informações sensíveis.

#### Objetivo

Verificar se os dados retornados pela API são adequados ao consumo do cliente e se informações sensíveis são protegidas.

#### Heurística

- Error Guessing;
- análise de dados sensíveis;
- análise de limites e variações de entrada.

#### Escopo explorado

- `POST /api/users`;
- `GET /api/users`;
- paginação;
- perfis de usuário;
- campos retornados na resposta.

#### Notas

- `(I) A consulta de usuários retornou HTTP 200 e estrutura paginada com os campos page, limit, total e items.`
- `(I) Foi observado que os itens retornados incluem o campo passwordHash.`
- `(R) A exposição de passwordHash representa risco de segurança.`
- `(D) O comportamento foi registrado como BUG-001.`
- `(P) A resposta deveria retornar somente os campos necessários para consulta?`

#### Defeitos

- BUG-001 — Endpoint de usuários expõe `passwordHash`;
- severidade: S2 — Alta;
- status: Aberto.

#### Evidências

Evidência registrada de forma sanitizada no repositório.

---

### Sessão EXP-003 — Criação e consulta de análises de bugs

#### Identificação

- ID: EXP-003
- Testador: Leonardo Nascimento
- Módulo: Análises de bugs
- Status: Planejada
- Data e hora de início: A registrar
- Duração: A registrar

#### Test Charter

Explorar a criação e a consulta de análises de relatos de bugs, variando as informações de impacto, abrangência, risco e dados obrigatórios.

#### Objetivo

Verificar se a API valida os dados recebidos e se a severidade sugerida é coerente com os critérios cadastrados.

#### Heurística

- Error Guessing;
- análise de valores extremos;
- análise de dados ausentes;
- abordagem baseada em risco.

#### Escopo a explorar

- `POST /api/bug-reviews`;
- `GET /api/bug-reviews`;
- `GET /api/bug-reviews/{id}`;
- descrição vazia;
- campos obrigatórios ausentes;
- identificador inexistente;
- combinação de perda de dados e bloqueio de função essencial;
- combinação de risco financeiro ou de segurança.

#### Notas

- `(I) A registrar durante a execução.`
- `(R) A registrar durante a execução.`
- `(P) A registrar durante a execução.`

#### Defeitos

Nenhum defeito será registrado nesta sessão antes da execução real.

#### Evidências

A registrar após a execução.

---

## 4. Registro de execução das sessões

As sessões planejadas serão atualizadas após a execução manual.

Para cada sessão, deverão ser registrados:

- data e hora reais;
- duração real;
- funcionalidades exploradas;
- informações observadas;
- riscos identificados;
- defeitos encontrados;
- perguntas levantadas;
- evidências;
- conclusão da sessão.

## 5. Observação

Os itens marcados como planejados não representam testes executados.

Os resultados somente serão preenchidos após a exploração real no Swagger UI ou Postman.