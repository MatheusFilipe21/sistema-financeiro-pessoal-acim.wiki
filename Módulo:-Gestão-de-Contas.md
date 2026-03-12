# 📖 Módulo: Gestão de Contas
> **Objetivo:** Controlar as diferentes contas bancárias, carteiras físicas ou contas de investimento do usuário, permitindo o acompanhamento de saldos de forma centralizada.

---

# 🏦 Feature: Gestão de Contas

## 📌 Regras de Negócio

**1. Unicidade Composta (Conta + Pessoa):**
* O sistema não deve permitir que a mesma Pessoa tenha duas contas com o mesmo Nome (ex: "Nubank" para o Marido e "Nubank" para a Esposa é permitido. Duas contas "Nubank" para o Marido é proibido).
* A validação deve ocorrer na combinação (`nome`, `pessoa_id`).

**2. Imutabilidade de Saldo Manual:**
* O saldo exibido no Card não deve ser editável diretamente nesta tela. Ele deve ser o resultado calculado de: Saldo Inicial (no cadastro) + Soma das Receitas - Soma das Despesas.
* *Nota: Para este MVP, o cadastro deve pedir um "Saldo Inicial".*

**3. Proteção de Integridade (Exclusão):**
* Uma conta não pode ser excluída se houver Transações vinculadas a ela.
* Tentativas de exclusão devem retornar erro 409 Conflict.

**4. Vínculo Obrigatório:**
* Toda conta deve pertencer obrigatoriamente a uma Pessoa cadastrada e ativa.

---

## ⚙️ Requisitos Funcionais (RF)

| ID | Descrição | Tipo | Prioridade |
|---|---|---|---|
| **RF53** | O sistema deve expor `POST /contas` recebendo: Nome, ID da Pessoa, Nome do Banco (para ícone) e Saldo Inicial. | Backend | Alta |
| **RF54** | O sistema deve expor `GET /contas` aceitando `nome` (texto) e `pessoaId` (long) como filtros opcionais (Specification). | Backend | Alta |
| **RF55** | O endpoint de listagem deve retornar um DTO (`ContaResumoDTO`) contendo: ID, Nome, Nome da Pessoa, Banco e Saldo Atual. | Backend | Alta |
| **RF56** | O frontend deve implementar o componente `AccountFilterComponent` (Input Nome + Select Pessoa) e injetá-lo no `FilterContainer`. | Frontend | Alta |
| **RF57** | O frontend deve implementar o componente `AccountCardContent` para exibir o logo do banco, nome e Saldo formatado em moeda (R$). | Frontend | Alta |
| **RF58** | O Select de Pessoas no filtro e no formulário deve ser alimentado por uma chamada ao endpoint `GET /pessoas` (Select Label/Value). | Frontend | Média |
| **RF59** | O sistema deve validar a unicidade do par Nome + PessoaId antes de salvar/atualizar. | Backend | Crítica |

---

## 📊 Requisitos Não Funcionais (RNF)

| ID | Descrição | Categoria |
|---|---|---|
| **RNF31** | O cálculo do saldo deve ser performático. Se houver muitas transações, considerar criar um campo "saldo_atual" na tabela conta que é atualizado via Trigger ou Evento de Domínio a cada transação. | Performance |
| **RNF32** | O campo "Banco" deve ser um Enum ou lista fixa no Frontend para garantir que o ícone correto seja carregado (ex: NUBANK, ITAU, DINHEIRO). | UI/UX |
| **RNF33** | O Saldo deve ser exibido com cor condicional no Card (Verde se positivo, Vermelho se negativo). | Usabilidade |

---

## 💬 Mensagens Esperadas (UX e API)

| Código | Tipo | Mensagem |
|---|---|---|
| **201** | Sucesso | ✅ (Location Header) |
| **400** | Validação | ⚠️ "O Saldo Inicial é obrigatório (pode ser zero)." |
| **404** | Integridade | ❌ "A Pessoa informada para o vínculo não foi encontrada." |
| **409** | Duplicidade | ⚠️ "A pessoa selecionada já possui uma conta com o nome 'Nubank'." |
| **409** | Vínculo | ⚠️ "Não é possível excluir a conta pois existem transações financeiras vinculadas a ela. Tente inativá-la." |