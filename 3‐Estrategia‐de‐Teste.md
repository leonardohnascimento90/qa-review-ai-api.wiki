# Estratégia de Teste

## Objetivo

Validar o comportamento real da QA Review AI API, verificando autenticação, autorização, gerenciamento de usuários, análise de bugs, severidades, paginação, health check e documentação Swagger.

A estratégia será baseada em evidências obtidas no Swagger, no código da API e nas respostas reais dos endpoints.

## Escopo

### Dentro do escopo

- autenticação de usuários;
- validação de credenciais;
- geração e uso de token JWT;
- autorização de rotas protegidas;
- cadastro de usuários;
- consulta paginada de usuários;
- criação de análises de bugs;
- consulta de análises;
- consulta de análise por ID;
- consulta de severidades;
- cadastro de severidades;
- edição de severidades;
- health check;
- documentação Swagger;
- validação de respostas HTTP;
- segurança das informações retornadas.

### Fora do escopo atual

- testes do front-end;
- testes de infraestrutura de produção;
- testes de carga ainda não executados;
- avaliação científica do modelo de inteligência artificial;
- integração com provedores externos não validados;
- correção do defeito de exposição de passwordHash.

## Endpoints priorizados

### Prioridade crítica

- `POST /api/auth/login`;
- `POST /api/bug-reviews`;
- `GET /api/bug-reviews`;
- `GET /api/bug-reviews/{id}`;
- `GET /api/users`.

### Prioridade alta

- `POST /api/users`;
- `GET /api/severities`;
- `POST /api/severities`;
- `PUT /api/severities/{id}`.

### Prioridade média

- `GET /api/health`;
- `GET /api/docs`.

## Tipos de teste

### Testes funcionais

Validar se cada endpoint realiza a operação descrita no Swagger.

### Testes de autenticação

Validar:

- login com credenciais válidas;
- login com senha inválida;
- login com usuário inexistente;
- ausência de token;
- token inválido;
- token expirado.

### Testes de autorização

Validar se cada perfil acessa somente as operações permitidas.

Os perfis e permissões devem ser confirmados com a execução dos endpoints protegidos.

### Testes de contrato

Comparar:

- método HTTP;
- rota;
- campos obrigatórios;
- tipos dos campos;
- resposta de sucesso;
- códigos de erro;
- estrutura dos objetos retornados.

### Testes de segurança

Verificar se a API evita expor:

- senhas;
- tokens;
- passwordHash;
- chaves de integração;
- stack trace;
- dados internos desnecessários.

Foi identificado um defeito real no endpoint `GET /api/users`, que retorna `passwordHash`.

### Testes de paginação

Validar os parâmetros:

- `page`;
- `limit`.

Também validar:

- total de registros;
- quantidade de itens;
- comportamento para páginas vazias;
- valores inválidos;
- limites máximos.

### Testes negativos

Executar requisições com:

- corpo vazio;
- campos obrigatórios ausentes;
- tipos inválidos;
- identificador inexistente;
- token ausente;
- token inválido;
- valores fora do formato esperado.

### Testes exploratórios

Explorar comportamentos não cobertos pelos exemplos do Swagger, especialmente:

- relatos incompletos;
- relatos ambíguos;
- severidades inconsistentes;
- respostas inesperadas;
- dados sensíveis;
- falhas de autorização;
- paginação com valores extremos.

## Priorização por risco

| Risco | Impacto | Prioridade |
|---|---|---|
| Falha no login | Impede o acesso à API | Crítica |
| Acesso indevido a rota protegida | Compromete a segurança | Crítica |
| Exposição de passwordHash | Expõe informação sensível | Alta |
| Análise de bug incorreta | Afeta a triagem do defeito | Alta |
| Paginação incorreta | Pode ocultar ou duplicar dados | Alta |
| Severidade incorreta | Afeta a priorização dos bugs | Alta |
| Health check indisponível | Dificulta o monitoramento | Média |
| Swagger desatualizado | Dificulta o uso e os testes | Média |

## Dados de teste

Utilizar somente dados de teste locais.

Não registrar na Wiki ou no repositório:

- senhas;
- tokens;
- passwordHash;
- chaves de API;
- dados pessoais reais.

## Critérios de entrada

A execução dos testes pode começar quando:

- a API estiver em execução;
- o Swagger estiver acessível;
- existir um usuário de teste;
- o login retornar token;
- as rotas estiverem disponíveis;
- o ambiente local estiver identificado.

## Critérios de saída

A rodada será considerada concluída quando:

- todos os endpoints prioritários forem executados;
- respostas de sucesso forem registradas;
- respostas de erro forem registradas;
- defeitos encontrados forem documentados;
- informações sensíveis forem omitidas;
- resultados forem comparados com o Swagger;
- nenhum resultado for registrado sem evidência.

## Evidências

As evidências podem incluir:

- capturas do Swagger;
- códigos HTTP;
- respostas JSON sanitizadas;
- resultados dos testes;
- identificadores dos defeitos;
- data e ambiente da execução.

Antes de publicar qualquer evidência, remover tokens, senhas, hashes e dados pessoais.

## Situação atual

Até o momento foram confirmados:

- login com resposta HTTP 200;
- login inválido com resposta HTTP 401;
- geração de token;
- retorno de dados do usuário autenticado;
- consulta paginada de usuários;
- exposição indevida de passwordHash no retorno de usuários.

Os demais endpoints ainda devem ser executados e registrados individualmente.