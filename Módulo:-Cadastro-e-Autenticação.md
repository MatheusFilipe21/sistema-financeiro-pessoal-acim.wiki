# Módulo: Cadastro e Autenticação

## 📝 Feature: Cadastro de Novo Usuário

### 📌 Regras de Negócio

**1. Cadastro único por e-mail**
* Cada e-mail deve ser único no sistema.
* Tentativas de cadastro com e-mail já existente devem ser rejeitadas com erro.

**2. Validação de senha**
* A senha deve conter:
  * no mínimo 8 caracteres
  * ao menos uma letra maiúscula
  * ao menos uma letra minúscula
  * ao menos um número
* Senhas fora desse padrão devem ser recusadas.

**3. Validação de e-mail**
* O e-mail deve estar em formato válido (ex: `nome@dominio.com`).
* E-mails inválidos devem gerar erro de validação.

**4. Campos obrigatórios**
* Todos os campos (nome, e-mail, senha) são obrigatórios.
* Se qualquer campo estiver ausente ou vazio, o cadastro falha.

**5. Armazenamento seguro**
* A senha deve ser armazenada utilizando hash seguro (BCrypt).
* Nenhuma senha deve ser gravada ou trafegada em texto puro.

---

### ⚙️ Requisitos Funcionais (RF)

| ID | Descrição | Tipo | Prioridade |
|---|---|---|---|
| **RF01** | O sistema deve permitir o cadastro de um novo usuário informando nome, e-mail e senha. | Funcional | Alta |
| **RF02** | O sistema deve validar formato de e-mail antes de persistir. | Funcional | Alta |
| **RF03** | O sistema deve validar complexidade mínima da senha. | Funcional | Alta |
| **RF04** | O sistema deve impedir cadastro com e-mail duplicado. | Funcional | Alta |
| **RF05** | O sistema deve retornar uma mensagem clara em caso de erro de validação. | Funcional | Média |
| **RF06** | O sistema deve armazenar a senha com hash BCrypt. | Funcional | Crítica |
| **RF07** | O endpoint deve estar disponível em `/autenticacao/cadastro`. | Técnico | Alta |

---

### 📊 Requisitos Não Funcionais (RNF)

| ID | Descrição | Categoria |
|---|---|---|
| **RNF01** | O tempo máximo de resposta do endpoint `/autenticacao/cadastro` deve ser inferior a 800ms. | Performance |
| **RNF02** | O endpoint deve ser acessível apenas via HTTPS. | Segurança |
| **RNF03** | O sistema deve registrar logs de criação de usuário com data/hora e IP de origem. | Observabilidade |
| **RNF04** | O endpoint de cadastro deve ser documentado no Swagger, incluindo os DTOs de requisição e resposta. | Qualidade |
| **RNF05** | A cobertura de teste da funcionalidade deve ser de no mínimo 80% (verificado via JaCoCo). | Qualidade |
| **RNF06** | O código deve passar pelo Quality Gate do SonarQube (sem vulnerabilidades críticas). | Qualidade |

---

### 💬 Mensagens Esperadas (UX e API)

| Código | Tipo | Mensagem (Exemplo do ErroPadraoDTO) |
|---|---|---|
| **201** | Sucesso | ✅ Usuário cadastrado com sucesso. |
| **400** | Erro de validação | ⚠️ Dados inválidos. Verifique os campos obrigatórios. |
| **400** | E-mail duplicado | ⚠️ O e-mail informado já está cadastrado. |
| **400** | Senha fraca | ⚠️ A senha deve ter pelo menos 8 caracteres, uma letra maiúscula, uma minúscula e um número. |
| **422** | Erro de formato | ⚠️ E-mail inválido. Informe um e-mail válido. |
| **500** | Erro interno | ❌ Ocorreu um erro no servidor. Tente novamente mais tarde. |

---

## 🔐 Feature: Login e Geração de Token JWT

### 📌 Regras de Negócio

**1. Autenticação (E-mail e Senha):**
* O usuário deve enviar email e senha (em texto puro) via JSON.
* O sistema deve usar o `AuthenticationManager` do Spring Security para validar as credenciais.

**2. Verificação de Credenciais:**
* O `AuthenticationManager` deve usar o `UserDetailsService` para buscar o usuário pelo e-mail no banco.
* Ele deve usar o `PasswordEncoder` (BCrypt) para comparar a senha enviada com o hash armazenado no banco.

**3. Falha na Autenticação (401):**
* Se o e-mail não for encontrado OU a senha estiver incorreta, o sistema deve retornar `HTTP 401 (Unauthorized)` com uma mensagem de erro genérica ("E-mail ou senha inválidos").

**4. Sucesso na Autenticação (Geração de Token):**
* Se as credenciais estiverem corretas, o sistema deve gerar um Token JWT assinado.
* O token (Payload) deve conter o id (ou email) do usuário e o seu role (`ROLE_USUARIO`).

**5. Expiração do Token:**
* O token JWT deve ter um tempo de expiração definido (ex: 8 horas).

---

### ⚙️ Requisitos Funcionais (RF)

| ID | Descrição | Tipo | Prioridade |
|---|---|---|---|
| **RF08** | O sistema deve expor um endpoint `POST /autenticacao/login`. | Técnico | Alta |
| **RF09** | O endpoint deve receber um DTO `DadosAutenticacao` contendo email e senha (com `@Valid`). | Funcional | Alta |
| **RF10** | O sistema deve usar o `AuthenticationManager` do Spring Security para validar as credenciais (e-mail e senha hasheada). | Funcional | Crítica |
| **RF11** | Em caso de sucesso na autenticação, o sistema deve usar o TokenService para gerar um Token JWT assinado e com expiração. | Funcional | Crítica |
| **RF12** | O endpoint deve retornar `HTTP 200 (OK)` e um DTO `DadosTokenJWT` (contendo o token) em caso de sucesso. | Funcional | Alta |
| **RF13** | O sistema deve retornar `HTTP 401 (Unauthorized)` se a autenticação falhar (e-mail não existe ou senha incorreta). | Funcional | Alta |

---

### 📊 Requisitos Não Funcionais (RNF)

| ID | Descrição | Categoria |
|---|---|---|
| **RNF07** | O tempo máximo de resposta do endpoint `/autenticacao/login` deve ser inferior a 800ms. | Performance |
| **RNF08** | O endpoint deve ser acessível apenas via HTTPS. | Segurança |
| **RNF09** | O Token JWT deve ter um tempo de expiração configurável (ex: 8 horas). | Segurança |
| **RNF10** | A chave secreta (secret) usada para assinar o JWT deve ser externalizada (em `application.properties` ou variáveis de ambiente). | Segurança |
| **RNF11** | O endpoint de login deve ser documentado no Swagger, incluindo os DTOs de requisição e resposta. | Qualidade |
| **RNF12** | A cobertura de teste da funcionalidade deve ser de no mínimo 80% (verificado via JaCoCo). | Qualidade |
| **RNF13** | O código deve passar pelo Quality Gate do SonarQube (sem vulnerabilidades críticas). | Qualidade |

---

### 💬 Mensagens Esperadas (UX e API)

| Código | Tipo | Mensagem (Exemplo do ErroPadraoDTO) |
|---|---|---|
| **200** | Sucesso (JSON) | `{"token": "ey...[token JWT]..."}` |
| **400** | Erro de Validação | ⚠️ "O campo 'email' é obrigatório." (Se o JSON vier vazio) |
| **401** | Não Autorizado | ⚠️ "E-mail ou senha inválidos." (Erro de autenticação) |
| **500** | Erro interno | ❌ "Ocorreu um erro no servidor. Tente novamente mais tarde." |