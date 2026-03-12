# 📖 Módulo: Gestão de Transações Financeiras
> **Objetivo:** Registrar, editar e acompanhar todas as movimentações de dinheiro do usuário (entradas e saídas), sendo o coração do controle financeiro do sistema.

---

# 💸 Feature: Gestão de Transações Financeiras

## 📌 Regras de Negócio

**1. Tipagem Rígida e Filtro de Categoria:**
* A transação deve ser classificada como `RECEITA` ou `DESPESA`.
* A listagem de Categorias no formulário deve respeitar esse tipo (ex: Se marcar "Despesa", listar apenas categorias `DESPESA` e `AMBOS`).

**2. Vínculo de Origem/Destino (Conta ou Cartão):**
* Toda transação deve estar vinculada a uma Categoria e a uma fonte de recursos (uma Conta Bancária **OU** um Cartão de Crédito).

**3. Impacto de Saldo (Efeito Colateral):**
* Transações vinculadas a uma **Conta Bancária** que estejam com status `PAGO`/`EFETIVADO` devem impactar o saldo da conta imediatamente (soma para receita, subtrai para despesa).
* Se a transação for editada (valor alterado) ou excluída, o saldo da conta deve ser recalculado de forma proporcional.
* *Nota: Transações em Cartão de Crédito não afetam o saldo da conta diretamente no ato da compra, entram na fatura (lógica de fatura será tratada no futuro).*

**4. Data de Competência vs Pagamento:**
* A transação deve registrar a data em que ocorreu/ocorrerá. Para o MVP, usaremos uma única `Data de Lançamento` para posicionar a transação no calendário (Mês/Ano).

---

## ⚙️ Requisitos Funcionais (RF)

| ID | Descrição | Tipo | Prioridade |
|---|---|---|---|
| **RF78** | O sistema deve expor `POST /transacoes` recebendo: Descrição, Valor, Data, Tipo (Receita/Despesa), Status (Pendente/Pago), CategoriaId e ContaId/CartaoId. | Backend | Crítica |
| **RF79** | O sistema deve expor `GET /transacoes` paginado, filtrando obrigatoriamente por um período (ex: Mês/Ano) e opcionalmente por Conta, Cartão ou Categoria. | Backend | Alta |
| **RF80** | O sistema deve expor `PUT /transacoes/{id}` e lidar com o ajuste de saldo caso o valor, tipo ou conta da transação sejam alterados. | Backend | Crítica |
| **RF81** | O sistema deve expor `DELETE /transacoes/{id}` e reverter o impacto no saldo da conta afetada. | Backend | Crítica |
| **RF82** | O frontend deve implementar o formulário com combos dependentes (A escolha do Tipo filtra as Categorias compatíveis disponíveis no select). | Frontend | Alta |
| **RF83** | O frontend deve exibir uma listagem/tabela mensal, contendo um filtro rápido de navegação entre meses (ex: `< Janeiro 2026 >`). | Frontend | Alta |

---

## 📊 Requisitos Não Funcionais (RNF)

| ID | Descrição | Categoria |
|---|---|---|
| **RNF41** | A atualização do saldo da Conta e a persistência da Transação devem ocorrer dentro da mesma transação de banco de dados (`@Transactional`) para garantir a propriedade ACID. | Arquitetura |
| **RNF42** | O campo "Valor" deve ser estritamente maior que zero (a indicação se soma ou subtrai vem do campo "Tipo"). | Regra/Dados |
| **RNF43** | A tabela de transações deve possuir um índice no banco de dados para a coluna de `data_lancamento`, otimizando as buscas mensais. | Performance |

---

## 💬 Mensagens Esperadas (UX e API)

| Código | Tipo | Mensagem |
|---|---|---|
| **201** | Sucesso | ✅ (Location Header) Lançamento registrado com sucesso. |
| **400** | Validação | ⚠️ "O valor da transação deve ser maior que zero." |
| **400** | Validação | ⚠️ "É obrigatório informar uma Conta Bancária ou um Cartão de Crédito." |
| **404** | Integridade | ❌ "A Categoria informada não foi encontrada." |