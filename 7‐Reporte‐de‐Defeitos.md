# Reporte de Defeitos

**Baseado na ISO/IEC/IEEE 29119-3:2021 — Test Documentation e em práticas de gestão de defeitos.**

## BUG-001 — Endpoint de usuários expõe passwordHash

### Identificação

- ID: BUG-001
- Título: Endpoint de usuários expõe o campo sensível `passwordHash`
- Testador: Leonardo Nascimento
- Data e hora da identificação: 10 de agosto de 2026 — horário da execução a registrar
- Status: Aberto
- Ambiente: Local
- Versão ou referência do software: branch `main`
- Endpoint: `GET /api/users`
- Caso de teste relacionado: `CT-USER-001 — Consulta de usuários autenticada`

### Pré-condições

- API em execução;
- usuário administrador disponível;
- autenticação realizada com sucesso;
- token JWT válido;
- acesso ao Swagger UI ou Postman.

### Passos para reproduzir

1. Executar `POST /api/auth/login` com credenciais válidas de administrador.
2. Autorizar o Swagger ou o Postman com o token recebido.
3. Executar `GET /api/users`.
4. Informar `page=1` e `limit=10`, quando aplicável.
5. Verificar os campos retornados dentro de `items`.

### Resultado esperado

A resposta deve apresentar somente os dados necessários para a consulta dos usuários, como:

- `id`;
- `name`;
- `email`;
- `role`;
- `createdAt`;
- `updatedAt`.

O campo `passwordHash` não deve ser retornado ao cliente da API.

### Resultado atual

A requisição retorna HTTP 200 e apresenta usuários dentro de uma resposta paginada.

Entretanto, cada item também contém o campo sensível `passwordHash`.

### Evidência

A evidência foi obtida durante a execução manual de `GET /api/users` no Swagger UI e no Postman.

A evidência pública deve estar sanitizada e não pode apresentar:

- token JWT;
- senha;
- hash completo;
- dados pessoais desnecessários.

Referência da evidência:

[Consulta de usuários — evidência sanitizada](https://github.com/leonardohnascimento90/qa-review-ai-api/tree/main/qa/evidence)

### Impacto

A exposição do `passwordHash` aumenta o risco de vazamento de informações relacionadas às credenciais dos usuários.

Mesmo sendo um valor criptografado, esse campo não é necessário para o consumidor da API e deve permanecer restrito ao processamento interno do servidor.

### Severidade

S2 — Alta

Justificativa: o defeito expõe uma informação sensível em uma resposta HTTP, gerando risco de segurança e violando o princípio de minimização de dados retornados.

### Prioridade

Alta

Justificativa: o defeito deve ser analisado e corrigido antes de uma eventual disponibilização pública ou utilização produtiva da API.

### Rastreabilidade

- Requisito relacionado: RF-004 — Gerenciamento de usuários;
- Regra relacionada: dados sensíveis não devem ser expostos nas respostas;
- Caso de teste: CT-USER-001;
- Wiki relacionada: Plano de Testes;
- Projeto relacionado: QA Review AI — Plano de Testes.

### Observações

O defeito permanece aberto para acompanhamento.

A correção não faz parte desta rodada de documentação. Após eventual correção, o caso de teste deverá ser executado novamente para confirmar que o campo `passwordHash` não é mais retornado.