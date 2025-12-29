# 🧪 Casos de Teste - Funcionais

**Projeto:** SauceDemo E-commerce  
**Módulo:** Login & Checkout  
**Executor:** Matheus Pereira Salvador  

---

## 📌 Cenário 1: Autenticação (Login)

### CT001 - Login com Sucesso (Caminho Feliz)
* **Descrição:** Validar se um usuário padrão consegue acessar a loja.
* **Pré-condições:** Estar na página inicial (`saucedemo.com`).
* **Dados de Teste:**
    * Usuário: `standard_user`
    * Senha: `secret_sauce`
* **Status:** ✅ **Aprovado**

| Passo | Ação | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Inserir o usuário no campo "Username". | O campo deve aceitar o texto. |
| 2 | Inserir a senha no campo "Password". | O campo deve mascarar os caracteres. |
| 3 | Clicar no botão "Login". | Redirecionar para a página de produtos (`/inventory.html`). |
| 4 | Validar o título da página. | Deve exibir o texto "Products". |

### CT002 - Tentativa de Login Bloqueado
* **Descrição:** Garantir que usuários bloqueados vejam a mensagem de erro apropriada.
* **Dados de Teste:**
    * Usuário: `locked_out_user`
    * Senha: `secret_sauce`
* **Status:** ✅ **Aprovado**

| Passo | Ação | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Preencher usuário e senha. | Dados preenchidos. |
| 2 | Clicar em "Login". | O acesso deve ser impedido (permanecer na mesma tela). |
| 3 | Verificar mensagem de erro. | Deve exibir: *"Epic sadface: Sorry, this user has been locked out."* |


---

## 📌 Cenário 2: Fluxo de Compra (Checkout)

### CT003 - Validação Visual de Produtos (Perfil Problemático)
* **Descrição:** Verificar se as imagens dos produtos carregam corretamente para perfis instáveis.
* **Dados de Teste:**
    * Usuário: `problem_user`
    * Senha: `secret_sauce`
* **Status:** ❌ **Reprovado** (Incidente registrado: [BUG-001](./bugs/bug-001-imagens-incorretas.md))

| Passo | Ação | Resultado Esperado | Resultado Obtido |
| :--- | :--- | :--- | :--- |
| 1 | Realizar login com usuário problemático. | Login realizado com sucesso. | Login OK. |
| 2 | Verificar as imagens dos produtos na vitrine. | Cada produto deve ter sua foto correspondente. | **Falha:** Todos os produtos exibem a mesma imagem genérica de cachorro. |

### CT004 - Compra Completa com Sucesso (End-to-End)
* **Descrição:** Realizar o ciclo completo de compra de um produto.
* **Pré-condições:** Estar logado como `standard_user`.
* **Status:** ✅ **Aprovado**

| Passo | Ação | Resultado Esperado |
| :--- | :--- | :--- |
| 1 | Na tela de produtos, clicar em "Add to cart" na "Sauce Labs Backpack". | O botão deve mudar para "Remove" e o ícone do carrinho deve mostrar "1". |
| 2 | Clicar no ícone do Carrinho (canto superior direito). | Redirecionar para a página do carrinho (`/cart.html`). |
| 3 | Clicar em "Checkout". | Redirecionar para página de informações (`/checkout-step-one.html`). |
| 4 | Preencher Nome, Sobrenome e CEP (Zip Code). | Campos preenchidos. |
| 5 | Clicar em "Continue". | Redirecionar para o Resumo (`/checkout-step-two.html`). Valor total deve ser $32.39. |
| 6 | Clicar em "Finish". | Redirecionar para tela final (`/checkout-complete.html`). |
| 7 | Validar mensagem de sucesso. | Deve exibir: *"Thank you for your order!"* |