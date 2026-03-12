# 📖 Módulo: Gestão de Cartões de Crédito
> **Objetivo:** Controlar os cartões de crédito do usuário, permitindo a gestão de limites, datas de vencimento, dias de fechamento e o acompanhamento das faturas e despesas atreladas a cada cartão.

# 💳 Feature: Gestão de Cartões de Crédito

## 📌 Regras de Negócio

**1. Validação de Datas:**
* **Dia de Vencimento:** Deve ser um número inteiro entre 1 e 31.
* **Dia de Fechamento:** Deve ser um número inteiro entre 1 e 31 (geralmente cerca de 7 a 10 dias antes do vencimento).
* *Nota: O sistema não precisa validar calendário (ex: Fevereiro 30), apenas o intervalo numérico para fins de configuração.*

**2. Identificação Visual:**
* Para facilitar a distinção entre múltiplos cartões do mesmo banco (ex: Nubank Físico vs Nubank Virtual), o cadastro deve solicitar os últimos 4 dígitos do cartão (Opcional, mas recomendado).

**3. Unicidade:**
* Não permitir dois cartões com o mesmo Nome/Apelido para a mesma Pessoa.

**4. Integridade na Exclusão:**
* Não é possível excluir um cartão que possua faturas (fechadas ou abertas) ou parcelamentos vinculados.

---

## ⚙️ Requisitos Funcionais (RF)

| ID | Descrição | Tipo | Prioridade |
|---|---|---|---|
| **RF60** | O sistema deve expor `POST /cartoes` recebendo: Nome, PessoaId, Limite, DiaVencimento, DiaFechamento e UltimosDigitos. | Backend | Alta |
| **RF61** | O sistema deve expor `GET /cartoes` aceitando filtros: `nome` (texto), `pessoaId` (select) e `diaVencimento` (numero). | Backend | Alta |
| **RF62** | O retorno da listagem (`CartaoDTO`) deve incluir um campo calculado ou flag indicando se o cartão está "Perto do Vencimento" (opcional para v2, mas bom prever no DTO). | Backend | Média |
| **RF63** | O frontend deve implementar o componente `CreditCardFilterComponent` contendo: Input Nome, Select Pessoa e Select/Input Dia Vencimento. | Frontend | Alta |
| **RF64** | O frontend deve implementar o componente `CreditCardContentComponent` para ser injetado no card genérico. | Frontend | Alta |
| **RF65** | O `CreditCardContentComponent` deve exibir visualmente: Nome, Últimos 4 dígitos (ex: `**** 1234`), Nome do Titular e Dia de Vencimento em destaque. | Frontend | Alta |
| **RF66** | O sistema deve validar se o Dia de Fechamento e Dia de Vencimento são válidos (1-31). | Backend | Alta |

---

## 📊 Requisitos Não Funcionais (RNF)

| ID | Descrição | Categoria |
|---|---|---|
| **RNF34** | O layout do `CreditCardContentComponent` deve assemelhar-se visualmente a um cartão físico (ex: gradiente css ou bordas arredondadas específicas), se possível. | UI/UX |
| **RNF35** | O campo "Limite" deve ser armazenado como `BigDecimal` no Java e `Decimal/Numeric` no Banco de Dados para evitar erros de arredondamento. | Dados |
| **RNF36** | A validação de exclusão deve ser rápida (query indexada por `cartao_id` na tabela de transações/faturas). | Performance |

---

## 💬 Mensagens Esperadas (UX e API)

| Código | Tipo | Mensagem |
|---|---|---|
| **201** | Sucesso | ✅ (Location Header) |
| **400** | Validação | ⚠️ "O Dia de Vencimento deve ser entre 1 e 31." |
| **409** | Duplicidade | ⚠️ "Esta pessoa já possui um cartão cadastrado com este apelido." |
| **409** | Vínculo | ⚠️ "Não é possível excluir o cartão pois existem faturas vinculadas." |