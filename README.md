# 🛒 QA Manual & Processes - SauceDemo

![Status](https://img.shields.io/badge/Status-Active-brightgreen)
![Type](https://img.shields.io/badge/Type-Manual%20Testing-blue)
![Focus](https://img.shields.io/badge/Focus-Process%20%26%20Documentation-orange)

Repositório dedicado à documentação de **Processos de Qualidade (QA)**, simulando o ciclo de vida de testes de um e-commerce real (SauceDemo).

O objetivo deste projeto é demonstrar competências em **Planejamento**, **Escrita de Casos de Teste**, **Report de Bugs** e **Rastreabilidade**, seguindo as melhores práticas do mercado (ISTQB/Agile).

---

## 📂 Documentação do Projeto (Navegação)

| Documento | Descrição | Ícone |
| :--- | :--- | :---: |
| **[Plano de Teste](./docs/01-plano-de-teste.md)** | Estratégia, escopo (In/Out), ferramentas e critérios de aceite. | 📑 |
| **[Casos de Teste](./docs/02-casos-de-teste.md)** | Roteiros de execução passo-a-passo (Step-by-step) e BDD. | 🧪 |
| **[Bug Report](./docs/bugs/bug-001-imagens-incorretas.md)** | Relatório técnico de um defeito crítico com evidências e logs. | 🐞 |
| **[Matriz de Rastreabilidade](./docs/03-matriz-rastreabilidade.md)** | Vínculo entre Requisitos, Testes e Bugs (Cobertura). | 🕸️ |

---

## 🧠 Metodologia Aplicada

Neste projeto, simulei a atuação de um QA inserido em um time Ágil (Scrum):

1.  **Análise de Requisitos:** Leitura das funcionalidades esperadas da loja (Login, Vitrine, Cart, Checkout).
2.  **Planejamento:** Definição do que seria testado priorizando riscos críticos (Checkout).
3.  **Modelagem:** Escrita de casos de teste detalhados, cobrindo caminhos felizes e exceções.
4.  **Execução & Report:** Simulação da execução onde um bug de severidade **Crítica** foi encontrado no perfil `problem_user`.
5.  **Rastreabilidade:** Garantia de que todos os requisitos de negócio (RN) foram cobertos por pelo menos um teste.

## 🛠️ Ferramentas Simuladas

Embora a documentação esteja em Markdown (para versionamento no Git), a estrutura segue o padrão de ferramentas corporativas:

* **Gestão de Testes:** Zephyr Scale / TestRail
* **Gestão de Bugs:** Jira / Azure DevOps
* **Evidências:** Captura de tela e Logs de Console

---
Desenvolvido por **Matheus Pereira Salvador** 🚀