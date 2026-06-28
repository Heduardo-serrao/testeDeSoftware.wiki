# Documentação API – Autenticação

## Endpoint

POST /api/login

## Descrição

Endpoint responsável por validar as credenciais do usuário antes de permitir o acesso ao sistema.

---

## Headers

Content-Type: application/json

---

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