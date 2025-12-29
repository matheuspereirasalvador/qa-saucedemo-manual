# 📑 Plano de Teste - SauceDemo E-commerce

**Versão:** 1.0  
**Autor:** Matheus Pereira Salvador  
**Data:** 29/12/2025  

---

## 1. Introdução
Este documento descreve a estratégia de testes para validação da loja virtual **SauceDemo**. O objetivo é garantir a qualidade das funcionalidades críticas de compra, login e inventário antes do lançamento em produção.

## 2. Escopo
### ✅ O que SERÁ testado (In Scope)
* **Módulo de Login:** Autenticação de usuários padrão, bloqueados e com problemas de performance.
* **Catálogo de Produtos:** Visualização, ordenação (Preço/Nome) e detalhes do produto.
* **Carrinho de Compras:** Adição, remoção e persistência de itens.
* **Checkout:** Fluxo completo de compra (Dados de entrega -> Resumo -> Finalização).

### ❌ O que NÃO será testado (Out of Scope)
* Integração real com gateways de pagamento (Cartão de Crédito real).
* Testes de carga/stress (serão cobertos em outro projeto).
* Compatibilidade com navegadores obsoletos (IE 11).

## 3. Estratégia de Testes
Serão aplicados níveis de teste funcionais e não-funcionais:

* **Testes Funcionais:** Execução manual de casos de teste baseados em cenários de uso reais (Black Box).
* **Testes de Regressão:** Re-execução de testes críticos após correções de bugs.
* **Testes de Usabilidade:** Verificação da facilidade de navegação e clareza das mensagens de erro.

## 4. Ferramentas
| Ferramenta | Finalidade |
| :--- | :--- |
| **Jira / GitHub Issues** | Gestão de defeitos (Bug Tracking). |
| **Zephyr / Excel** | Gestão de casos de teste. |
| **Chrome DevTools** | Simulação de dispositivos móveis e inspeção de elementos. |

## 5. Critérios de Aceite (Definition of Done)
Uma funcionalidade será considerada "Pronta" quando:
1.  Todos os Casos de Teste críticos passarem.
2.  Nenhum bug de severidade "Crítica" ou "Alta" estiver aberto.
3.  A documentação de evidências estiver anexada.

---