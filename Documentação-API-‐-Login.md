# Documentação da API – Login

## Endpoint

POST /api/login

## Descrição

Endpoint responsável por autenticar um usuário no sistema. O login é realizado utilizando e-mail e senha cadastrados.

---

## Requisição

### Headers

| Chave | Valor |
|-------|-------|
| Content-Type | application/json |

### Body

```json
{
  "email": "usuario@email.com",
  "password": "123456"
}
```

---

## Respostas

### 200 – Login realizado com sucesso

```json
{
  "success": true
}
```

---

### 400 – Dados inválidos

Exemplos:

- E-mail inválido
- Senha não informada

```json
{
  "success": false,
  "error": "E-mail inválido"
}
```

---

### 401 – Credenciais inválidas

```json
{
  "success": false,
  "error": "E-mail ou senha incorretos."
}
```

---

## Validações

- O e-mail deve possuir formato válido.
- A senha deve ser informada.
- O usuário deve existir no banco de dados.
- A senha deve corresponder ao hash armazenado.