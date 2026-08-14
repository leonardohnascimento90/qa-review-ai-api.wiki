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

---

## Sessão EXP-001 — Autenticação e consulta de usuários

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
      <td>10 de agosto de 2026, aproximadamente 20:39</td>
      <td>Leonardo Nascimento</td>
      <td>Autenticação e consulta de usuários</td>
    </tr>
  </tbody>
</table>

**Test Charter:**

Explore os fluxos de autenticação e consulta de usuários pelo Swagger UI.

Com a API QA Review AI em ambiente local, utilizando o Swagger UI disponível em `http://localhost:3000/api/docs`.

Para descobrir se usuários válidos conseguem realizar login, autorizar o Swagger com um token JWT e consultar usuários sem exposição indevida de informações sensíveis.

**Tamanho da Sessão:**

Cerca de 30 minutos.

**Notas\*:**

&nbsp;&nbsp;&nbsp;&nbsp;1. (I) Consegui realizar o login com credenciais válidas de administrador e a API retornou HTTP 200.

&nbsp;&nbsp;&nbsp;&nbsp;2. (I) A resposta do login apresentou um token JWT e os dados do usuário autenticado.

&nbsp;&nbsp;&nbsp;&nbsp;3. (I) Consegui autorizar o Swagger utilizando o token recebido.

&nbsp;&nbsp;&nbsp;&nbsp;4. (I) A consulta `GET /api/users` retornou HTTP 200 com os campos de paginação `page`, `limit`, `total` e `items`.

&nbsp;&nbsp;&nbsp;&nbsp;5. (I) A resposta apresentou usuários com os perfis `admin` e `analyst`.

&nbsp;&nbsp;&nbsp;&nbsp;6. (I) Os itens retornados pela consulta também apresentaram o campo `passwordHash`.

&nbsp;&nbsp;&nbsp;&nbsp;7. (R) A exposição de `passwordHash` pode representar risco de segurança, pois uma informação sensível está sendo enviada na resposta da API.

&nbsp;&nbsp;&nbsp;&nbsp;8. (R) A ausência de filtragem dos dados retornados pode permitir que informações internas sejam visualizadas por clientes da aplicação.

(*) Podem ser (I)nformações ou (R)iscos.

**Defeitos:**

&nbsp;&nbsp;&nbsp;&nbsp;**1.** O endpoint `GET /api/users` retorna o campo `passwordHash` nos itens da resposta, embora esse campo não seja necessário para a consulta dos usuários.

&nbsp;&nbsp;&nbsp;&nbsp;Esse comportamento foi registrado como BUG-001, com severidade S2 — Alta e status Aberto.

**Perguntas:**

&nbsp;&nbsp;&nbsp;&nbsp;**1.** O campo `passwordHash` deveria ser removido da resposta do endpoint `GET /api/users`?

&nbsp;&nbsp;&nbsp;&nbsp;**2.** Existem outros endpoints que também podem estar retornando informações internas dos usuários?

&nbsp;&nbsp;&nbsp;&nbsp;**3.** A resposta da consulta de usuários deveria utilizar um objeto específico para ocultar campos sensíveis?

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