# 🐞 BUG-001: Imagens dos produtos não correspondem à descrição

**Autor:** Matheus Pereira Salvador  
**Data:** 29/12/2025  
**Status:** 🔴 Aberto  

---

## 📋 Resumo
Ao realizar o login com um usuário específico, todas as imagens da vitrine de produtos são substituídas por uma imagem padrão (cachorro), impedindo a visualização real do item que está sendo comprado.

## 🏷️ Classificação
| Categoria | Nível | Justificativa |
| :--- | :--- | :--- |
| **Severidade** | 🔥 **Crítica** | Afeta a decisão de compra e a integridade visual da loja inteira. |
| **Prioridade** | ⚡ **Alta** | Precisa ser corrigido antes do próximo deploy. |
| **Ambiente** | Produção (Chrome Versão 120.0 - Linux) | |

---

## 👣 Passos para Reproduzir
1. Acessar a URL `https://www.saucedemo.com/`.
2. Inserir o usuário: `problem_user`.
3. Inserir a senha: `secret_sauce`.
4. Clicar no botão **Login**.
5. Observar as imagens dos produtos na página `/inventory.html`.

---

## ✅ Resultado Esperado
Cada produto (Mochila, Camiseta, Luz de Bike) deve exibir sua respectiva foto detalhada.

## ❌ Resultado Atual
Todos os produtos estão exibindo a mesma imagem genérica (foto de um cachorro), independentemente da descrição ou título.

---

## 📸 Evidências (Screenshots/Logs)

**Anexo 1: Vitrine com erro**

![Vitrine com Erro](../imagens/imagem-erro-vitrine.png)

**Console do Navegador (Log):**
```text
GET [https://www.saucedemo.com/static/media/sl-404.168b1cce.jpg](https://www.saucedemo.com/static/media/sl-404.168b1cce.jpg) 404 (Not Found)
Error: Source image missing for product_id=4