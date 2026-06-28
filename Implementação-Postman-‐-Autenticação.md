# Implementação – Autenticação

## Endpoint

POST http://localhost:3000/api/login

---

## Teste 01

Usuário autenticado

```json
{
    "email":"usuario@email.com",
    "password":"123456"
}
```

Resultado esperado

200

---

## Teste 02

Senha inválida

```json
{
    "email":"usuario@email.com",
    "password":"123"
}
```

Resultado esperado

401

---

## Teste 03

Usuário inexistente

```json
{
    "email":"naoexiste@email.com",
    "password":"123456"
}
```

Resultado esperado

401

---

## Script

```javascript
pm.test("Status esperado", function () {
    pm.expect(pm.response.code).to.be.oneOf([200,401]);
});
```