# 📖 Glossário do Projeto (SFP-ACIM)

Bem-vindo ao glossário do Sistema Financeiro Pessoal. Aqui padronizamos os termos e siglas utilizados no dia a dia do desenvolvimento para manter a comunicação da equipe sempre alinhada.

### 📌 Gestão e Fluxo de Trabalho
* **US (User Story / História de Usuário):** Funcionalidade ou melhoria que entrega valor direto e visível ao usuário final (ex: criar tela de login).
* **TK (Task / Tarefa Técnica):** Trabalho focado na engenharia e estrutura do código, invisível para o usuário, mas vital para a saúde do sistema (ex: migração para Java 25).
* **PR (Pull Request / Solicitação de Integração):** Solicitação oficial para que o time revise o seu código antes dele ser integrado (merge) nas branches principais (`develop` ou `main`).
* **DoD (Definition of Done / Definição de Pronto):** Checklist obrigatório (Critérios de Aceite) que define as regras para uma tarefa ser considerada 100% concluída.

### 🧪 Qualidade e Testes
* **E2E (End-to-End / Ponta-a-Ponta):** Testes automatizados que simulam o usuário real usando o sistema completo (Frontend + Backend + Banco de Dados), escritos em Python/Selenium.
* **BDD (Behavior-Driven Development / Desenvolvimento Guiado por Comportamento):** Foco em escrever os testes de API (Cucumber) e E2E (Behave) usando cenários legíveis e focados no negócio (Dado, Quando, Então).
* **Quality Gate (Portão de Qualidade):** Trava de segurança do SonarQube na nossa pipeline. O código só passa se não tiver bugs críticos e mantiver a cobertura de testes (JaCoCo) acima de 80%.

### 🏗️ Arquitetura e Infraestrutura
* **Monorepo (Monorepository / Repositório Único):** Padrão arquitetural onde todo o sistema (Backend, Frontend e E2E) vive centralizado em um único repositório no GitHub.
* **DevContainer (Development Container / Container de Desenvolvimento):** Nosso ambiente de desenvolvimento isolado via Docker. Garante que todos rodem exatamente as mesmas versões (Java, Node, Chrome) sem sujar o sistema operacional nativo.
* **CI/CD (Continuous Integration and Continuous Delivery / Integração e Entrega Contínuas):** Nossa esteira automatizada no GitHub Actions que compila, testa e valida o código a cada push.
* **JWT (JSON Web Token / Token Web em JSON):** Padrão de token criptografado utilizado para manter a sessão e a autenticação segura dos usuários na API.
* **LTS (Long-Term Support / Suporte de Longo Prazo):** Versão de uma tecnologia (como o nosso Java 25) que recebe atualizações de segurança e correções de bugs garantidas por vários anos.