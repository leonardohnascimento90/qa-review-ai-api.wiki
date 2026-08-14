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

<html>
<body>
<!--StartFragment--><html><head></head><body><h2><span>Sessão EXP-001 — Autenticação e consulta de usuários</span></h2><p><em><span>Inspirado no artigo de John Bach sobre Session-Based Test Management (2001).</span></em></p>
Data e Hora do Início | Nome do Testador | Módulo
-- | -- | --
10 de agosto de 2026, aproximadamente 20:39 | Leonardo Nascimento | Autenticação e consulta de usuários

<p><strong><span>Test Charter:</span></strong></p><p><span>Explore os fluxos de autenticação e consulta de usuários pelo Swagger UI.</span></p><p><span>Com a API QA Review AI em ambiente local, utilizando o Swagger UI disponível em </span><code><span>http://localhost:3000/api/docs</span></code><span>.</span></p><p><span>Para descobrir se usuários válidos conseguem realizar login, autorizar o Swagger com um token JWT e consultar usuários sem exposição indevida de informações sensíveis.</span></p><p><strong><span>Tamanho da Sessão:</span></strong></p><p><span>Cerca de 30 minutos.</span></p><p><strong><span>Notas*:</span></strong></p><p><span>&nbsp;&nbsp;&nbsp;&nbsp;1. (I) Consegui realizar o login com credenciais válidas de administrador e a API retornou HTTP 200.</span></p><p><span>&nbsp;&nbsp;&nbsp;&nbsp;2. (I) A resposta do login apresentou um token JWT e os dados do usuário autenticado.</span></p><p><span>&nbsp;&nbsp;&nbsp;&nbsp;3. (I) Consegui autorizar o Swagger utilizando o token recebido.</span></p><p><span>&nbsp;&nbsp;&nbsp;&nbsp;4. (I) A consulta </span><code><span>GET /api/users</span></code><span> retornou HTTP 200 com os campos de paginação </span><code><span>page</span></code><span>, </span><code><span>limit</span></code><span>, </span><code><span>total</span></code><span> e </span><code><span>items</span></code><span>.</span></p><p><span>&nbsp;&nbsp;&nbsp;&nbsp;5. (I) A resposta apresentou usuários com os perfis </span><code><span>admin</span></code><span> e </span><code><span>analyst</span></code><span>.</span></p><p><span>&nbsp;&nbsp;&nbsp;&nbsp;6. (I) Os itens retornados pela consulta também apresentaram o campo </span><code><span>passwordHash</span></code><span>.</span></p><p><span>&nbsp;&nbsp;&nbsp;&nbsp;7. (R) A exposição de </span><code><span>passwordHash</span></code><span> pode representar risco de segurança, pois uma informação sensível está sendo enviada na resposta da API.</span></p><p><span>&nbsp;&nbsp;&nbsp;&nbsp;8. (R) A ausência de filtragem dos dados retornados pode permitir que informações internas sejam visualizadas por clientes da aplicação.</span></p><p><span>(*) Podem ser (I)nformações ou (R)iscos.</span></p><p><strong><span>Defeitos:</span></strong></p><p><strong><span>1.</span></strong><span> O endpoint </span><code><span>GET /api/users</span></code><span> retorna o campo </span><code><span>passwordHash</span></code><span> nos itens da resposta, embora esse campo não seja necessário para a consulta dos usuários.</span></p><p><span>Esse comportamento foi registrado como BUG-001, com severidade S2 — Alta e status Aberto.</span></p><p><strong><span>Perguntas:</span></strong></p><p><strong><span>1.</span></strong><span> O campo </span><code><span>passwordHash</span></code><span> deveria ser removido da resposta do endpoint </span><code><span>GET /api/users</span></code><span>?</span></p><p><strong><span>2.</span></strong><span> Existem outros endpoints que também podem estar retornando informações internas dos usuários?</span></p><p><strong><span>3.</span></strong><span> A resposta da consulta de usuários deveria utilizar um objeto específico para ocultar campos sensíveis?</span></p></body></html><!--EndFragment-->
</body>
</html>

---

## Sessão EXP-002 — Consulta e cadastro de usuários

*Inspirado no artigo de John Bach sobre Session-Based Test Management (2001).*

<table>
  <thead>
    <tr>
      <th>Data e Hora do Início</th>
      <th>Nome do Testador</th>
      <th>Módulo</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>A registrar</td>
      <td>Leonardo Nascimento</td>
      <td>Usuários — consulta e cadastro</td>
    </tr>
  </tbody>
</table>

**Test Charter:**

Explore as funcionalidades de cadastro e consulta de usuários pelo Postman.

Com a collection QA Review AI e a API em ambiente local, utilizando as requisições `POST /api/users` e `GET /api/users`.

Para descobrir se os dados dos usuários são validados corretamente, se a consulta retorna paginação adequada e se informações sensíveis são protegidas na resposta.

**Tamanho da Sessão:**

A registrar.

**Notas\*:**

&nbsp;&nbsp;&nbsp;&nbsp;1. (I) A consulta de usuários retornou HTTP 200.

&nbsp;&nbsp;&nbsp;&nbsp;2. (I) A resposta apresentou estrutura paginada com os campos `page`, `limit`, `total` e `items`.

&nbsp;&nbsp;&nbsp;&nbsp;3. (I) Foram retornados usuários com os perfis `admin` e `analyst`.

&nbsp;&nbsp;&nbsp;&nbsp;4. (I) Os itens retornados incluíram o campo `passwordHash`.

&nbsp;&nbsp;&nbsp;&nbsp;5. (R) A exposição de `passwordHash` representa risco de segurança.

&nbsp;&nbsp;&nbsp;&nbsp;6. (R) A resposta pode estar retornando mais informações do que o necessário para o consumo do cliente.

(*) Podem ser (I)nformações ou (R)iscos.

**Defeitos:**

&nbsp;&nbsp;&nbsp;&nbsp;**1.** O endpoint `GET /api/users` retorna o campo `passwordHash` nos itens da resposta.

&nbsp;&nbsp;&nbsp;&nbsp;Esse comportamento foi registrado como BUG-001, com severidade S2 — Alta e status Aberto.

**Perguntas:**

&nbsp;&nbsp;&nbsp;&nbsp;**1.** A resposta de `GET /api/users` deveria retornar somente os campos necessários para consulta?

&nbsp;&nbsp;&nbsp;&nbsp;**2.** O campo `passwordHash` também é retornado por outras funcionalidades da API?

&nbsp;&nbsp;&nbsp;&nbsp;**3.** O cadastro de usuários possui validações para impedir dados obrigatórios ausentes ou inválidos?