# Relatório de Teste – Autenticação

## Endpoint

POST /api/login

## Ambiente

Ferramenta: Postman

Execução local

---

## Evidências

### Usuário autenticado

Esperado

200

Obtido

200

Status

Aprovado

---

### Usuário sem permissão

Esperado

401

Obtido

401

Status

Aprovado

---

### Credenciais inválidas

Esperado

401

Obtido

401

Status

Aprovado

---

## Resumo

| Testes | Aprovados | Reprovados |
|---------|-----------|-----------|
|3|3|0|

---

## Conclusão

A autenticação apresentou comportamento conforme o esperado para credenciais válidas e inválidas.