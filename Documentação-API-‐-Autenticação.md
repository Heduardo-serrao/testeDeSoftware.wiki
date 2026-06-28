# Documentação API – Autenticação

## Endpoint

POST /api/login

## Descrição

Endpoint responsável por validar as credenciais do usuário antes de permitir o acesso ao sistema.

---

## Headers

Content-Type: application/json

---
## Observações

O endpoint `/api/login` é responsável apenas pela autenticação do usuário, validando as credenciais informadas.

Após a autenticação, o controle de autorização é realizado nas ações protegidas da aplicação, por meio da verificação da sessão do usuário (`getSession()`) e da validação de permissões de acesso, conforme as regras de negócio implementadas.

## Body

```json
{
    "email":"usuario@email.com",
    "password":"123456"
}
```

---

## Respostas

### 200

```json
{
    "success":true
}
```

---

### 401

```json
{
    "success":false,
    "error":"E-mail ou senha incorretos."
}
```

---

### 400

```json
{
    "success":false,
    "error":"E-mail inválido"
}
```