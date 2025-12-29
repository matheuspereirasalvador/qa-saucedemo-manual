# 🕸️ Matriz de Rastreabilidade de Requisitos (RTM)

**Projeto:** SauceDemo E-commerce  
**Data:** 29/12/2025  

---

## 📊 Visão Geral
Esta matriz garante a cobertura de testes, ligando cada Requisito de Negócio (RN) aos seus respectivos Casos de Teste (CT) e Defeitos encontrados.

| ID Req | Requisito Funcional | Prioridade | Casos de Teste (Cobertura) | Status da Execução | Bugs Vinculados |
| :--- | :--- | :---: |:---------------------------| :---: | :--- |
| **RN-01** | **Autenticação de Usuários:** O sistema deve permitir login de usuários cadastrados e bloquear inativos. | Alta | CT001, CT002               | ✅ Sucesso | - |
| **RN-02** | **Catálogo de Produtos:** O sistema deve exibir fotos, preços e descrições corretas para todos os itens. | Alta | CT003                      | ❌ Falha | [BUG-001](./bugs/bug-001-imagens-incorretas.md) |
| **RN-03** | **Checkout:** O usuário deve conseguir adicionar itens ao carrinho e finalizar a compra. | Crítica | CT004                      | ✅ Sucesso | - |

---

## 📈 Métricas de Qualidade

* **Requisitos Cobertos:** 3/3 (100%)
* **Taxa de Sucesso:** 75% (3 de 4 CTs passaram)
* **Defeitos em Aberto:** 1 (Crítico)