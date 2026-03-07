# 👤 Feature: Gestão de Dados do Usuário (Meus Dados)

## 📌 Regras de Negócio

**1. Acesso via Menu:**
* O acesso à funcionalidade se dá através de um menu suspenso (`mat-menu`) localizado no ícone de perfil (deve ser um círculo com as iniciais do usuário) na Toolbar.

**2. Carregamento e Edição:**
* O formulário deve abrir (preferencialmente em Dialog) preenchido com os dados atuais do usuário.
* O usuário pode alterar Nome e E-mail.

**3. Validação de Unicidade:**
* O sistema deve impedir (via backend) que o usuário altere seu e-mail para um que já esteja em uso por outra conta.

**4. Persistência e Reflexo:**
* Ao salvar, os dados são enviados ao servidor.
* Em caso de sucesso, o nome exibido na barra superior (se houver) deve ser atualizado instantaneamente.

---

## ⚙️ Requisitos Funcionais (RF)

| ID | Descrição | Tipo | Prioridade |
|---|---|---|---|
| **RF27** | O sistema deve exibir um menu suspenso ao clicar no ícone de perfil com a opção "Meus Dados". | Frontend | Média |
| **RF28** | O sistema deve buscar os dados atuais do usuário (`GET /usuarios/eu`) ao abrir a edição. | Integração | Alta |
| **RF29** | O sistema deve apresentar um formulário com Nome (Obrigatório) e E-mail (Obrigatório e Válido). | Frontend | Alta |
| **RF30** | O sistema deve enviar as alterações para o backend (`PATCH`) ao confirmar. | Integração | Crítica |
| **RF31** | O sistema deve tratar erros de conflito de dados (E-mail duplicado) exibindo mensagem amigável. | Frontend | Alta |
| **RF32** | O sistema deve atualizar o estado da aplicação (Nome exibido na tela) após o sucesso da edição. | Frontend | Média |

---

## 📊 Requisitos Não Funcionais (RNF)

| ID | Descrição | Categoria |
|---|---|---|
| **RNF21** | A abertura do Dialog de edição deve ter transição suave (padrão Material). | UX |

---

## 💬 Mensagens Esperadas (UX e API)

| Código | Tipo | Mensagem (Exemplo) |
|---|---|---|
| **200** | Sucesso | ✅ "Dados atualizados com sucesso!" |
| **400** | Dados Inválidos | ⚠️ "Já existe um usuário com o e-mail informado." |
| **422** | Validação | ⚠️ "O nome é obrigatório." |
| **500** | Erro | ❌ "Serviço indisponível no momento." |