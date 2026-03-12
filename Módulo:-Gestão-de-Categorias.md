# 📖 Módulo: Gestão de Categorias
> **Objetivo:** Classificar e organizar as receitas e despesas em categorias personalizadas, facilitando a geração de relatórios e a análise do comportamento financeiro.

---

# 🏷️ Feature: Gestão de Categorias

## 📌 Regras de Negócio

**1. Unicidade por Usuário:**
* O sistema não deve permitir duas categorias com o mesmo nome para o mesmo usuário (ex: Não posso ter duas categorias "Alimentação").

**2. Tipagem Rígida:**
* Toda categoria deve ter um tipo definido: `RECEITA`, `DESPESA` ou `AMBOS`.
* Isso impactará quais categorias aparecem no combo de seleção na hora de lançar uma transação (ex: Ao lançar uma Despesa, não mostrar categorias que são puramente de Receita).

**3. Lógica do Limite (Orçamento):**
* O campo "Limite Mensal" é opcional.
* Ele só deve estar habilitado/visível se o Tipo for `DESPESA` ou `AMBOS`.
* Para este MVP, ao editar o limite, o sistema pode atualizar o valor vigente (não precisa de interface complexa de histórico agora, o backend cuida disso).

**4. Integridade na Exclusão:**
* Não é possível excluir uma categoria que já esteja vinculada a alguma Transação.
* Tentativas de exclusão devem retornar erro 409 Conflict.

**5. Identidade Visual:**
* O cadastro deve exigir (ou fornecer um padrão) um Ícone e/ou Cor para facilitar a leitura nos gráficos futuros.

---

## ⚙️ Requisitos Funcionais (RF)

| ID | Descrição | Tipo | Prioridade |
|---|---|---|---|
| **RF70** | O sistema deve expor `POST /categorias` recebendo: Nome, Tipo (Enum), Limite (Opcional), Ícone/Cor. | Backend | Alta |
| **RF71** | O sistema deve expor `GET /categorias` aceitando filtros: `nome` (texto) e `tipo` (Enum). | Backend | Alta |
| **RF72** | O retorno da listagem (`CategoriaDTO`) deve incluir o `limiteAtual` se aplicável. | Backend | Alta |
| **RF73** | O frontend deve implementar o `CategoryFilterComponent` (Input Nome + Select Tipo: Todos/Receita/Despesa). | Frontend | Alta |
| **RF74** | O frontend deve implementar o `CategoryContentComponent` (ou linhas da tabela) exibindo: Ícone, Nome, Badge do Tipo e Limite (se houver). | Frontend | Alta |
| **RF75** | O sistema deve validar se o Nome é único para aquele usuário. | Backend | Crítica |
| **RF76** | O sistema deve impedir cadastro de Limite se o tipo for apenas `RECEITA`. | Backend | Média |
| **RF77** | Ao buscar categorias para popular um Select (ex: na tela de Transação), o endpoint deve permitir filtrar por "Tipo Compatível" (ex: Se estou lançando despesa, trazer `DESPESA` + `AMBOS`). | Backend | Alta |

---

## 📊 Requisitos Não Funcionais (RNF)

| ID | Descrição | Categoria |
|---|---|---|
| **RNF37** | A listagem de categorias deve ser cacheada no Frontend (State ou Service) pois muda pouco e é usada em toda transação. | Performance |
| **RNF38** | O campo "Ícone" deve utilizar uma biblioteca padrão (ex: Material Icons string) para ser leve no banco. | UI/UX |
| **RNF39** | As cores das categorias devem ter contraste suficiente para gráficos de pizza/barra futuros. | UI/UX |
| **RNF40** | O Limite deve ser tratado como `BigDecimal` para evitar problemas de arredondamento monetário. | Dados |

---

## 💬 Mensagens Esperadas (UX e API)

| Código | Tipo | Mensagem |
|---|---|---|
| **201** | Sucesso | ✅ (Location Header) |
| **400** | Validação | ⚠️ "Categorias de Receita não podem ter limite de gastos definido." |
| **400** | Validação | ⚠️ "O Tipo da categoria é obrigatório." |
| **409** | Duplicidade | ⚠️ "Você já possui uma categoria cadastrada com o nome 'Lazer'." |
| **409** | Vínculo | ⚠️ "Não é possível excluir esta categoria pois existem transações vinculadas a ela." |