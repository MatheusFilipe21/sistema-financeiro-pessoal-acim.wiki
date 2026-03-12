# 📖 Módulo: Gestão de Pessoas
> **Objetivo:** Gerenciar o cadastro e a manutenção de pessoas atreladas às movimentações financeiras, facilitando a identificação de quem pagou ou recebeu determinado valor.

---

# 👥 Feature: Gestão de Pessoas

## 📌 Regras de Negócio

**1. Unicidade de Nome (Prevenção de Duplicidade):**
* O sistema não deve permitir o cadastro de duas pessoas com o mesmo nome exato (case insensitive).
* Caso ocorra, deve retornar um erro de conflito (409) informando que a pessoa já existe.

**2. Integridade Referencial (Proteção na Exclusão):**
* Antes de excluir uma pessoa, o backend deve verificar se existem registros nas tabelas `conta` ou `cartao` vinculados a este ID.
* Se houver vínculos, a exclusão deve ser bloqueada e uma mensagem amigável deve ser retornada (ex: "Não é possível excluir uma pessoa que possui contas vinculadas").

**3. Filtragem Otimizada (Specification):**
* A busca deve ser realizada via parâmetros de URL (Query Params).
* O filtro deve aceitar o parâmetro `nome` e realizar uma busca parcial (`LIKE %nome%`) ignorando maiúsculas/minúsculas.

**4. Interface Padronizada (Reuso):**
* O frontend deve, obrigatoriamente, utilizar o componente genérico `BaseCardComponent` para exibição e o `FilterContainerComponent` para a busca.

---

## ⚙️ Requisitos Funcionais (RF)

| ID | Descrição | Tipo | Prioridade |
|---|---|---|---|
| **RF46** | O sistema deve expor um endpoint `POST /pessoas` e `PUT /pessoas/{id}` recebendo um JSON com o Nome. | Backend | Alta |
| **RF47** | O sistema deve expor um endpoint `GET /pessoas` paginado, aceitando `nome` como filtro opcional. | Backend | Alta |
| **RF48** | O endpoint de listagem deve retornar um DTO paginado (`Page<PessoaDTO>`) contendo ID e Nome. | Backend | Alta |
| **RF49** | O sistema deve expor um endpoint `DELETE /pessoas/{id}` que valida a existência de vínculos antes de excluir. | Backend | Crítica |
| **RF50** | O frontend deve implementar o componente `PersonFilterComponent` (input texto) e injetá-lo no `FilterContainer`. | Frontend | Alta |
| **RF51** | O frontend deve implementar o componente `PersonCardContent` (exibindo Nome) e injetá-lo no `BaseCard`. | Frontend | Alta |
| **RF52** | O sistema deve tratar a exceção de `DataIntegrityViolation` no backend e converter para uma mensagem de erro 409 legível. | Backend | Alta |

---

## 📊 Requisitos Não Funcionais (RNF)

| ID | Descrição | Categoria |
|---|---|---|
| **RNF27** | A paginação padrão do endpoint `GET` deve ser de 20 itens por página, ordenada por Nome (ASC). | Performance |
| **RNF28** | O endpoint de exclusão deve responder em menos de 500ms, pois envolve apenas verificação de chaves estrangeiras. | Performance |
| **RNF29** | Deve ser criado um teste de integração (`@SpringBootTest`) validando o bloqueio da exclusão de pessoa com conta vinculada. | Qualidade |
| **RNF30** | O DTO de entrada deve validar que o campo "Nome" não esteja em branco/nulo (`@NotBlank`). | Segurança |

---

## 💬 Mensagens Esperadas (UX e API)

| Código | Tipo | Mensagem (Exemplo do ErroPadraoDTO) |
|---|---|---|
| **201** | Sucesso | ✅ (Sem corpo, `location` header preenchido) ou Objeto JSON criado. |
| **200** | Listagem | ✅ JSON com array `content` e metadados de `pageable`. |
| **400** | Validação | ⚠️ "O campo 'nome' é obrigatório." |
| **409** | Conflito (Duplicidade) | ⚠️ "Já existe uma pessoa cadastrada com o nome 'Fulano'." |
| **409** | Conflito (Vínculo) | ⚠️ "Não é possível excluir 'Fulano' pois existem contas ou cartões vinculados a ele." |
| **500** | Erro Interno | ❌ "Ocorreu um erro inesperado ao processar a solicitação." |