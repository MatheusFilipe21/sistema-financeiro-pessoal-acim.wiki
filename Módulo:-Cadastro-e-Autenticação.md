# 📖 Módulo: Cadastro e Autenticação
> **Objetivo:** Gerenciar a entrada, registro e segurança dos usuários na plataforma, garantindo o acesso protegido às informações financeiras.

---

# 📝 Feature: Cadastro de Novo Usuário

## 📌 Regras de Negócio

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

## ⚙️ Requisitos Funcionais (RF)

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

## 📊 Requisitos Não Funcionais (RNF)

| ID | Descrição | Categoria |
|---|---|---|
| **RNF01** | O tempo máximo de resposta do endpoint `/autenticacao/cadastro` deve ser inferior a 800ms. | Performance |
| **RNF02** | O endpoint deve ser acessível apenas via HTTPS. | Segurança |
| **RNF03** | O sistema deve registrar logs de criação de usuário com data/hora e IP de origem. | Observabilidade |
| **RNF04** | O endpoint de cadastro deve ser documentado no Swagger, incluindo os DTOs de requisição e resposta. | Qualidade |
| **RNF05** | A cobertura de teste da funcionalidade deve ser de no mínimo 80% (verificado via JaCoCo). | Qualidade |
| **RNF06** | O código deve passar pelo Quality Gate do SonarQube (sem vulnerabilidades críticas). | Qualidade |

---

## 💬 Mensagens Esperadas (UX e API)

| Código | Tipo | Mensagem (Exemplo do ErroPadraoDTO) |
|---|---|---|
| **201** | Sucesso | ✅ Usuário cadastrado com sucesso. |
| **400** | Erro de validação | ⚠️ Dados inválidos. Verifique os campos obrigatórios. |
| **400** | E-mail duplicado | ⚠️ O e-mail informado já está cadastrado. |
| **400** | Senha fraca | ⚠️ A senha deve ter pelo menos 8 caracteres, uma letra maiúscula, uma minúscula e um número. |
| **422** | Erro de formato | ⚠️ E-mail inválido. Informe um e-mail válido. |
| **500** | Erro interno | ❌ Ocorreu um erro no servidor. Tente novamente mais tarde. |

---

# 🔐 Feature: Login e Geração de Token JWT

## 📌 Regras de Negócio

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

## ⚙️ Requisitos Funcionais (RF)

| ID | Descrição | Tipo | Prioridade |
|---|---|---|---|
| **RF08** | O sistema deve expor um endpoint `POST /autenticacao/login`. | Técnico | Alta |
| **RF09** | O endpoint deve receber um DTO `DadosAutenticacao` contendo email e senha (com `@Valid`). | Funcional | Alta |
| **RF10** | O sistema deve usar o `AuthenticationManager` do Spring Security para validar as credenciais (e-mail e senha hasheada). | Funcional | Crítica |
| **RF11** | Em caso de sucesso na autenticação, o sistema deve usar o TokenService para gerar um Token JWT assinado e com expiração. | Funcional | Crítica |
| **RF12** | O endpoint deve retornar `HTTP 200 (OK)` e um DTO `DadosTokenJWT` (contendo o token) em caso de sucesso. | Funcional | Alta |
| **RF13** | O sistema deve retornar `HTTP 401 (Unauthorized)` se a autenticação falhar (e-mail não existe ou senha incorreta). | Funcional | Alta |

---

## 📊 Requisitos Não Funcionais (RNF)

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

## 💬 Mensagens Esperadas (UX e API)

| Código | Tipo | Mensagem (Exemplo do ErroPadraoDTO) |
|---|---|---|
| **200** | Sucesso (JSON) | `{"token": "ey...[token JWT]..."}` |
| **400** | Erro de Validação | ⚠️ "O campo 'email' é obrigatório." (Se o JSON vier vazio) |
| **401** | Não Autorizado | ⚠️ "E-mail ou senha inválidos." (Erro de autenticação) |
| **500** | Erro interno | ❌ "Ocorreu um erro no servidor. Tente novamente mais tarde." |

---

# 🔑 Feature: Recuperação e Redefinição de Senha

## 📌 Regras de Negócio

**1. Proteção contra Enumeração (Esqueci Senha):**
* Ao solicitar a recuperação, o sistema deve retornar `HTTP 200 (OK)` independentemente de o e-mail existir ou não na base.
* Isso impede que atacantes descubram quais e-mails estão cadastrados no sistema.

**2. Token de Uso Único (Stateless):**
* O link de recuperação deve conter um token JWT de curta duração (ex: 1 hora).
* Este token deve ser assinado usando a senha atual (hash) do usuário como parte da chave secreta. Isso garante que, assim que a senha for alterada, o token se torne inválido automaticamente (pois o hash mudou), sem necessidade de armazenamento no banco de dados.

**3. Envio de E-mail:**
* Se o usuário existir, o sistema deve enviar (ou simular logs em ambiente DEV) um e-mail contendo o link para o frontend com o token (ex: `/redefinir-senha?token=xyz`).

**4. Validação da Nova Senha:**
* A nova senha deve respeitar as mesmas regras de complexidade do cadastro: mínimo 8 caracteres, contendo letras maiúsculas, minúsculas e números.

**5. Redefinição e Invalidação:**
* Ao receber um token válido e uma nova senha válida, o sistema deve atualizar a senha no banco (gerando um novo hash BCrypt). Isso invalidará automaticamente o token usado e quaisquer outros tokens de recuperação gerados anteriormente para este usuário.

---

## ⚙️ Requisitos Funcionais (RF)

| ID | Descrição | Tipo | Prioridade |
|---|---|---|---|
| **RF14** | O sistema deve expor um endpoint `POST /autenticacao/esqueci-senha` que recebe um JSON com o e-mail. | Técnico | Alta |
| **RF15** | O sistema deve expor um endpoint `POST /autenticacao/redefinir-senha` que recebe um JSON com o token e a nova senha. | Técnico | Alta |
| **RF16** | O sistema deve gerar um Token JWT "Stateless" para recuperação, utilizando o hash da senha atual do usuário na assinatura. | Funcional | Crítica |
| **RF17** | O sistema deve enviar um e-mail (ou logar no console em DEV) com o link de recuperação se o usuário for encontrado. | Funcional | Alta |
| **RF18** | O sistema deve validar a complexidade da nova senha antes de efetuar a troca. | Funcional | Alta |
| **RF19** | O endpoint de redefinição deve validar a assinatura do token usando o hash atual do usuário no banco. | Funcional | Crítica |
| **RF20** | O sistema deve atualizar a senha do usuário com hash BCrypt em caso de sucesso. | Funcional | Crítica |

---

## 📊 Requisitos Não Funcionais (RNF)

| ID | Descrição | Categoria |
|---|---|---|
| **RNF14** | O token de recuperação deve ter um tempo de expiração curto (ex: 1 hora). | Segurança |
| **RNF15** | O mecanismo de token deve ser Stateless (sem persistência de token no banco de dados). | Arquitetura |
| **RNF16** | O envio de e-mail deve ser assíncrono ou rápido o suficiente para não travar a requisição HTTP por mais de 2 segundos. | Performance |
| **RNF17** | Os endpoints devem ser documentados no Swagger. | Qualidade |
| **RNF18** | A cobertura de teste da funcionalidade deve ser de no mínimo 80% (verificado via JaCoCo). | Qualidade |

---

## 💬 Mensagens Esperadas (UX e API)

| Código | Tipo | Mensagem (Exemplo do ErroPadraoDTO) |
|---|---|---|
| **200** | Solicitação Enviada | ✅ "Se o e-mail estiver cadastrado, você receberá um link de recuperação em instantes." |
| **200** | Senha Alterada | ✅ "Sua senha foi redefinida com sucesso." |
| **400** | Token Inválido | ⚠️ "O link de recuperação é inválido ou expirou. Solicite um novo." (Se a assinatura falhar) |
| **400** | Campos Inválidos | ⚠️ "O token e a nova senha são obrigatórios." |
| **422** | Senha Fraca | ⚠️ "A senha deve ter pelo menos 8 caracteres, uma letra maiúscula, uma minúscula e um número." |
| **500** | Erro interno | ❌ "Ocorreu um erro no servidor. Tente novamente mais tarde." |

---

# 🖥️ Feature: Estrutura do Dashboard e Controle de Acesso

## 📌 Regras de Negócio

**1. Proteção de Rota (Auth Guard):**
* O acesso à rota `/dashboard` (e suas filhas) deve ser restrito apenas a usuários com token JWT válido.
* Tentativas de acesso sem token ou com token expirado devem redirecionar o usuário imediatamente para `/login`.

**2. Layout Responsivo:**
* O menu lateral (Sidenav) deve exibir os links de navegação.
* A barra superior (Toolbar) deve exibir o botão de alternar menu (toggle), o nome do sistema ("Sistema Financeiro Pessoal - ACIM") e as ações de usuário (Perfil e Sair).
* Em dispositivos móveis, o menu deve fechar automaticamente ao clicar em um link.

**3. Logout (Sair):**
* Ao clicar em "Sair", o sistema deve remover o token armazenado (LocalStorage/SessionStorage) e redirecionar para a tela de Login.

## ⚙️ Requisitos Funcionais (RF)

| ID | Descrição | Tipo | Prioridade |
|---|---|---|---|
| **RF21** | O sistema deve implementar um AuthGuard para proteger as rotas do módulo administrativo. | Segurança | Crítica |
| **RF22** | O sistema deve ter um componente de Layout (DashboardLayout) contendo MatSidenav e MatToolbar. | Frontend | Alta |
| **RF23** | A Toolbar deve conter o botão "Menu" (esquerda) que expande/recolhe a barra lateral. | Frontend | Alta |
| **RF24** | A Toolbar deve conter o título "Sistema Financeiro Pessoal - ACIM" logo após o botão de menu. | Frontend | Média |
| **RF25** | A Toolbar deve conter ícones de "Perfil" e "Sair" alinhados à direita. | Frontend | Alta |
| **RF26** | O sistema deve implementar a lógica de Logout (limpeza de token e redirecionamento). | Frontend | Alta |

## 📊 Requisitos Não Funcionais (RNF)

| ID | Descrição | Categoria |
|---|---|---|
| **RNF19** | O layout deve se adaptar a telas desktop e mobile (Responsividade do Angular Material). | Usabilidade |
| **RNF20** | O redirecionamento em caso de token inválido deve ser imperceptível (imediato). | Performance |