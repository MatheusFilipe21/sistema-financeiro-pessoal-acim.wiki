# 🧩 Feature Técnica: Estrutura Base de Visualização (Cards e Tabelas)

## 📌 Regras de Negócio

**1. Content Projection:**
* O componente `CardBase` deve utilizar `<ng-content>` para permitir que o conteúdo interno (saldo, limite, dados específicos) seja injetado dinamicamente pelo componente pai.
* O componente `GridBase` deve atuar apenas como um organizador de layout (CSS Grid), sem manipular o conteúdo dos filhos.

**2. Padronização de Ações:**
* O `CardBase` deve possuir um Menu de Ações (botão "três pontinhos" / `more_vert`) no canto superior direito.
* Este menu deve conter as opções "Editar" e "Excluir", disparando eventos (`@Output()`) para o componente pai.

**3. Abstração de Tabela:**
* O componente `TabelaBase` deve renderizar colunas dinamicamente com base em uma configuração recebida via `@Input()`.
* Deve incluir paginação (`mat-paginator`) nativa e suporte a ordenação.

**4. Consistência e Adaptação de Filtro:**
* O `ContainerFiltro` deve ser adaptativo:
  * **Desktop:** Exibe os campos de filtro expandidos horizontalmente junto ao título.
  * **Mobile:** Exibe apenas um botão de ação que, ao clicar, abre uma gaveta lateral (`mat-sidenav`) contendo os filtros empilhados.

## ⚙️ Requisitos Funcionais (RF)

| ID | Descrição | Tipo | Prioridade |
|---|---|---|---|
| **RF39** | O sistema deve ter um componente `CardBaseComponent` utilizando `MatCard` com suporte a Avatar e Títulos. | Frontend | Alta |
| **RF40** | O `CardBaseComponent` deve possuir `@Output() editar` e `@Output() excluir` acionados através de um `MatMenu`. | Frontend | Alta |
| **RF41** | O `CardBaseComponent` deve ter área de `<ng-content>` para receber o corpo específico da entidade. | Frontend | Alta |
| **RF42** | O sistema deve ter um componente `GridBaseComponent` que organiza os cards em: 3 colunas (Desktop), 2 (Tablet) e 1 (Mobile). | Frontend | Média |
| **RF43** | O sistema deve ter um componente `TabelaBaseComponent` integrando `MatTable`, `MatSort` e `MatPaginator`. | Frontend | Alta |
| **RF44** | O `TabelaBaseComponent` deve receber definições de colunas e dados (`MatTableDataSource`) via `@Input`. | Frontend | Alta |
| **RF45** | O sistema deve ter um componente `ContainerFiltroComponent` que alterna entre visualização em linha (Desktop) e Sidenav/Drawer (Mobile). | Frontend | Média |

## 📊 Requisitos Não Funcionais (RNF)

| ID | Descrição | Categoria |
|---|---|---|
| **RNF24** | Os componentes base devem ser "Dumb Components" (não injetam serviços de API, apenas recebem e emitem dados). | Arquitetura |
| **RNF25** | O estilo visual deve seguir estritamente o Material Design 3 (espaçamento, tipografia e elevação). | UI/UX |
| **RNF26** | A responsividade deve ser tratada via CSS Grid e `BreakpointObserver` do Angular CDK. | Responsividade |