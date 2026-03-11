# 📜 Workflow de Desenvolvimento e Code Review

Este guia define o nosso fluxo de trabalho oficial. Nosso objetivo é garantir a estabilidade do **Sistema Financeiro Pessoal** através de revisões obrigatórias e automação de processos.

---

## 🌳 Arquitetura de Branches

* **`main`** 🔒: **Produção.** Código estável e pronto para o usuário final. **Apenas o Tech Lead realiza merges aqui.**
* **`develop`** 🔒: **Homologação/Staging.** Branch padrão de trabalho onde integramos as novas funcionalidades para testes.
* **Branches temporárias**: Criadas sempre a partir da `develop`. O padrão de nome é gerado automaticamente pelo GitHub (ex: `12-nome-da-task`).

---

## 🚀 O Fluxo de Trabalho (Passo a Passo)

### 1. Início da Tarefa e Vínculo de Código
Para que o sistema automatize o movimento dos cards, siga esta ordem:
1. No **GitHub Project**, escolha uma Issue em `A fazer`.
2. Abra a página da Issue e, no menu lateral direito (seção *Development*), clique em **Create a branch**.
3. **MUITO IMPORTANTE:** No campo **Source branch**, altere de `main` para **`develop`**.
4. Copie os comandos para o seu terminal:
   ```bash
   git fetch origin
   git checkout nome-da-branch-gerada
   ```
   *O card no Project moverá automaticamente para **Em andamento**.*

### 2. Desenvolvimento e Pull Request (PR)
1. Codifique a solução seguindo os padrões do projeto e faça o `git push`.
2. Abra um **Pull Request (PR)** apontando para a branch correta:
   * **Base:** `develop` ← **Compare:** `sua-branch`
3. Na descrição do PR, escreva obrigatoriamente `Closes #numero_da_issue`.
   *O card moverá automaticamente para **Em revisão**.*

### 3. O Ciclo de Code Review
O quadro de tarefas reflete o status da conversa no PR:
* **Request Changes:** Se o revisor solicitar mudanças, o card voltará para **Em andamento**. O autor deve ajustar o código e subir novos commits.
* **Approve:** Assim que o código receber um "Approve", o card pulará sozinho para **Homologação**.

### 4. Merge e Validação (Develop)
1. Após a aprovação (Approve), o merge deve ser concluído na branch `develop`.
2. Com o código em homologação, as tarefas vinculadas de testes (Manual, API, E2E) devem ser iniciadas.

### 5. Entrega em Produção (Main)
1. O Tech Lead abrirá um PR de Release: **Base:** `main` ← **Compare:** `develop`.
2. Ao concluir este merge e a Issue for fechada, o card moverá sozinho para **Pronto**.

---

## 🤝 Regras de Ouro da Revisão

> 1. **Ninguém aprova o próprio código.**
> 2. **Comentários Construtivos:** Se pedir mudança, explique o motivo. Se o código estiver excelente, elogie!
> 3. **Draft PR:** Se o trabalho ainda está no meio e você quer apenas um feedback antecipado, abra o PR como "Draft".

---

## ⚠️ Travas do Sistema (Rulesets)
* O push direto (sem PR) na `main` e `develop` está **bloqueado**.
* A branch `develop` exige obrigatoriamente **1 aprovação** para permitir o merge.
* A branch `main` só aceita merges realizados pelo administrador (**Tech Lead**).