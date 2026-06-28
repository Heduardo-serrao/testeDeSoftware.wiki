# Documentação API – Login

## Endpoint

POST /api/login

## Descrição

Realiza a autenticação de usuários cadastrados no sistema por meio de e-mail e senha.

## Requisição

### Headers

Content-Type: application/json

### Body

{
  "email": "usuario@email.com",
  "password": "123456"
}

## Respostas

### 200 – Login realizado

{
  "success": true
}

### 400 – Dados inválidos

{
  "success": false,
  "error": "E-mail inválido"
}

ou

{
  "success": false,
  "error": "Informe a senha"
}

### 401 – Credenciais inválidas

{
  "success": false,
  "error": "E-mail ou senha incorretos."
}