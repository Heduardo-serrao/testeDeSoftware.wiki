# Relatório de Teste – Cadastro

## Arquivo executado

Cadastro.robot

## Ambiente de testes

Ferramenta: Robot Framework

Biblioteca: SeleniumLibrary

Navegador: Google Chrome

URL: http://localhost:3000/cadastro

---

## Casos de Teste

### CT01 – Cadastro válido

Resultado esperado

Redirecionar para /rotinas

Resultado obtido

Redirecionamento realizado

Status

Aprovado

---

### CT02 – Nome inválido

Resultado esperado

Nome deve ter ao menos 2 caracteres

Resultado obtido

Mensagem apresentada corretamente

Status

Aprovado

---

### CT03 – Email inválido

Resultado esperado

E-mail inválido

Resultado obtido

Mensagem apresentada corretamente

Status

Aprovado

---

### CT04 – Senha curta

Resultado esperado

Senha deve ter ao menos 6 caracteres

Resultado obtido

Mensagem apresentada corretamente

Status

Aprovado

---

### CT05 – Email já cadastrado

Resultado esperado

Este e-mail já está cadastrado.

Resultado obtido

Mensagem apresentada corretamente

Status

Aprovado

---

## Resumo

|Total|Aprovados|Reprovados|
|---|---|---|
|5|5|0|

---

## Conclusão

Os testes automatizados validaram corretamente os principais cenários positivos e negativos da tela de cadastro.