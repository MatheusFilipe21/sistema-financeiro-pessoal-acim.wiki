# 📖 Módulo: Gestão de Dados do Usuário
> **Objetivo:** Permitir que o usuário gerencie seu próprio perfil, visualizando e atualizando suas informações pessoais, configurações de conta e preferências do sistema.

---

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

---

# 🔒 Feature: Alteração de Senha (Área Logada)

## 📌 Regras de Negócio

**1. Acesso via Menu:**
* A opção "Segurança" deve estar logo abaixo de "Meus Dados" no menu de perfil.

**2. Verificação de Autoria:**
* O usuário é obrigado a fornecer a Senha Atual. O backend validará se ela confere antes de permitir a troca.

**3. Política de Senha:**
* A Nova Senha deve atender aos requisitos de complexidade (Min 8 chars, Maiúscula, Minúscula, Número).
* A Confirmação de Senha deve ser idêntica à Nova Senha.

**4. Feedback de Segurança:**
* Os campos de senha devem ser limpos da memória/tela assim que a operação for concluída ou falhar, para evitar exposição acidental.

## ⚙️ Requisitos Funcionais (RF)

| ID | Descrição | Tipo | Prioridade |
|---|---|---|---|
| **RF33** | O sistema deve exibir a opção "Segurança" no menu de perfil. | Frontend | Média |
| **RF34** | O sistema deve abrir um formulário (Dialog) solicitando: Senha Atual, Nova Senha e Confirmar Nova Senha. | Frontend | Alta |
| **RF35** | O sistema deve validar visualmente a complexidade da nova senha (regex). | Frontend | Alta |
| **RF36** | O sistema deve bloquear o envio se a Nova Senha e a Confirmação forem diferentes. | Frontend | Alta |
| **RF37** | O sistema deve enviar a requisição de troca para o backend (`PATCH /usuarios/alterar-senha`). | Integração | Crítica |
| **RF38** | O sistema deve exibir erro específico caso a "Senha Atual" informada esteja incorreta. | Frontend | Alta |

## 📊 Requisitos Não Funcionais (RNF)

| ID | Descrição | Categoria |
|---|---|---|
| **RNF22** | O endpoint de alteração de senha deve responder em menos de 1 segundo para boa UX. | Performance |
| **RNF23** | As senhas não devem ser logadas no console do navegador em hipótese alguma. | Segurança |

## 💬 Mensagens Esperadas (UX e API)

| Código | Tipo | Mensagem (Exemplo) |
|---|---|---|
| **200/204** | Sucesso | ✅ "Senha alterada com sucesso." |
| **400/401** | Erro Credencial | ⚠️ "A senha atual está incorreta." |
| **400** | Divergência | ⚠️ "As senhas não conferem." |
| **422** | Senha Fraca | ⚠️ "A nova senha deve ter letras maiúsculas, minúsculas e números." |