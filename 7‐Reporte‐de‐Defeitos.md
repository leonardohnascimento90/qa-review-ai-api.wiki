# Defeito

**Baseado na ISO-29119-3 e em ferramentas de gestão de defeitos.**

## BUG-001 — Endpoint de usuários expõe passwordHash

| Campo | Informação |
|---|---|
| **ID** | BUG-001 |
| **Título** | Endpoint de usuários expõe o campo sensível `passwordHash` |
| **Testador** | Leonardo Nascimento |
| **Data e Hora** | 10 de agosto de 2026 — horário não registrado |
| **Resultado Esperado** | O endpoint `GET /api/users` deve retornar somente os dados necessários dos usuários, sem expor `passwordHash`. |
| **Resultado Atual** | A requisição retorna HTTP 200 e apresenta o campo `passwordHash` dentro dos itens da resposta paginada. |
| **Evidências** | Evidência obtida no Swagger UI e no Postman. Os arquivos públicos devem estar sanitizados, sem token, senha ou hash completo. |
| **Prioridade** | Alta — o defeito deve ser analisado antes de uma eventual utilização produtiva da API. |
| **Severidade** | S2 — Alta. O retorno de informação sensível gera risco de segurança. |
| **Informações sobre o Software** | QA Review AI API; ambiente local; API executada na porta 3000; branch `main`; endpoint `GET /api/users`. |
| **Rastreabilidade** | Requisito RF-004 — Gerenciamento de usuários; caso de teste CT-USER-001 — Consulta paginada de usuários. |
| **Status** | Aberto |

## Passos para reproduzir

1. Iniciar a API no ambiente local.
2. Executar `POST /api/auth/login` com credenciais válidas de administrador.
3. Autorizar o Swagger ou o Postman com o token JWT recebido.
4. Executar `GET /api/users`.
5. Verificar os campos retornados dentro de `items`.

## Impacto

O campo `passwordHash` não é necessário para o consumidor da API. Sua exposição aumenta o risco de vazamento de informações relacionadas às credenciais dos usuários.

## Observação

O defeito permanece aberto para acompanhamento. Após uma eventual correção, o caso `CT-USER-001` deverá ser executado novamente para confirmar que o campo `passwordHash` não é mais retornado.

Tokens, senhas e hashes completos não devem ser publicados na documentação ou nas evidências.