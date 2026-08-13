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

## 3. Sessões planejadas

### Sessão EXP-001 — Autenticação e autorização

#### Identificação

- ID: EXP-001
- Testador: Leonardo Nascimento
- Módulo: Autenticação e autorização
- Status: Planejada
- Data e hora de início: A registrar
- Duração: A registrar

#### Test Charter

Explorar os fluxos de autenticação e autorização da API, observando o comportamento com credenciais válidas, credenciais inválidas, token válido, token ausente e perfis diferentes.

#### Objetivo

Verificar se a API protege corretamente as rotas e diferencia autenticação de autorização.

#### Heurística

- Error Guessing;
- análise de estados;
- abordagem contrária à regra esperada.

#### Escopo explorado

- `POST /api/auth/login`;
- autorização no Swagger;
- acesso a rotas protegidas;
- token ausente;
- token inválido;
- perfis administrador e analista.

#### Notas

- `(I) A registrar durante a execução.`
- `(R) A registrar durante a execução.`
- `(P) A registrar durante a execução.`

#### Defeitos

Nenhum defeito será registrado nesta sessão antes da execução real.

#### Evidências

A registrar após a execução, sem publicar tokens ou senhas.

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

Evidência registrada de forma sanitizada no repositório. Nenhum hash, token ou senha deve ser publicado.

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

A registrar após a execução, sem publicar tokens ou informações sensíveis.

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