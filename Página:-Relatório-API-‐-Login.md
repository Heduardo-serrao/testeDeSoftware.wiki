# Relatório de Execução – Login

## Endpoint

POST /api/login

## Ambiente

Ferramenta: Postman

Ambiente: Local

---

## Casos de Teste

### CT01 – Login válido

Resultado esperado

200 OK

Resultado obtido

200 OK

Status

Aprovado

---

### CT02 – Email inválido

Resultado esperado

400 Bad Request

Resultado obtido

400 Bad Request

Status

Aprovado

---

### CT03 – Usuário inexistente

Resultado esperado

401 Unauthorized

Resultado obtido

401 Unauthorized

Status

Aprovado

---

### CT04 – Senha incorreta

Resultado esperado

401 Unauthorized

Resultado obtido

401 Unauthorized

Status

Aprovado

---

## Resumo

| Total | Aprovados | Reprovados |
|---------|-----------|-----------|
|4|4|0|

---

## Conclusão

Os testes executados apresentaram comportamento compatível com as validações implementadas pelo endpoint de autenticação.