# 💰 Sistema Financeiro Pessoal ACIM (SFP-ACIM)

Bem-vindo à nossa Wiki técnica. Enquanto o **README** foca no setup da máquina e instalação (Docker, DevContainers, WSL2), este espaço centraliza a **inteligência do negócio**: o comportamento dos módulos e a estratégia de validação.

---

## 🚀 Fluxo de Trabalho e Qualidade

Antes de iniciar qualquer tarefa, é obrigatório ler nossa estratégia de branches e o funcionamento do nosso Quality Gate (Pipeline). Isso garante que o código passe corretamente pelas etapas de Java (Spring Boot), Angular e os testes E2E.

👉 **[Workflow de Desenvolvimento e Code Review](./Workflow-de-Desenvolvimento)**

---

## 🏗️ Visão Geral do Ecossistema

O **SFP-ACIM** é um monorepo modular projetado para controle total de finanças. Nossa estrutura é baseada em três pilares:

1.  **Backend (Java 21 / Spring Boot 3):** API robusta que gerencia as regras de transações, cálculos de saldo e persistência em PostgreSQL 18.
2.  **Frontend (Angular v20):** Interface moderna e reativa, focada na experiência do usuário e dashboard financeiro.
3.  **Qualidade (Pirâmide de Testes):** Cobertura total desde JUnit (unitários) até Selenium/Behave com Python (E2E), garantindo que as regras de negócio financeiras nunca quebrem.

---

## 🧭 Como navegar nesta Wiki

Utilize o **menu lateral à direita** para acessar os detalhes de cada área:

* **Arquitetura e UI:** Padrões de componentes Angular e Design System.
* **Módulos do Sistema:** Regras de negócio específicas para cada funcionalidade (Contas, Cartões, Transações, etc).
* **Documentação de Testes:** Roteiros detalhados para validação manual e automatizada.

> **AVISO:** Certifique-se de que sua Issue está vinculada a uma branch criada a partir da `develop` para que o quadro de tarefas seja atualizado automaticamente.