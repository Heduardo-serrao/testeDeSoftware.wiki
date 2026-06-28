# Implementação do Teste – Login (Postman)

## Endpoint

POST http://localhost:3000/api/login

## Configuração

### Método

POST

### Headers

| Chave | Valor |
|-------|-------|
| Content-Type | application/json |

---

## Caso de Teste 01 – Login válido

### Body

```json
{
    "email":"usuario@email.com",
    "password":"123456"
}
```

### Tests

```javascript
pm.test("Status Code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Login realizado", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(true);
});
```

---

## Caso de Teste 02 – Email inválido

### Body

```json
{
    "email":"usuario",
    "password":"123456"
}
```

### Tests

```javascript
pm.test("Status Code deve ser 400", function () {
    pm.response.to.have.status(400);
});
```

---

## Caso de Teste 03 – Usuário inexistente

### Body

```json
{
    "email":"teste@email.com",
    "password":"123456"
}
```

### Tests

```javascript
pm.test("Status Code deve ser 401", function () {
    pm.response.to.have.status(401);
});
```

---

## Caso de Teste 04 – Senha incorreta

### Body

```json
{
    "email":"usuario@email.com",
    "password":"senhaerrada"
}
```

### Tests

```javascript
pm.test("Status Code deve ser 401", function () {
    pm.response.to.have.status(401);
});
```