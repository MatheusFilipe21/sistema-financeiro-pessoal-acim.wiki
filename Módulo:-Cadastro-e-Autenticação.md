# Módulo: Cadastro e Autenticação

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
  * opcionalmente um caractere especial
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
| **RNF01** | O tempo máximo de resposta do endpoint `/auth/register` deve ser inferior a 800ms. | Performance |
| **RNF02** | O endpoint deve ser acessível apenas via HTTPS. | Segurança |
| **RNF03** | O sistema deve registrar logs de criação de usuário com data/hora e IP de origem. | Observabilidade |
| **RNF04** | A cobertura de teste da funcionalidade deve ser de no mínimo 80% (verificado via JaCoCo). | Qualidade |
| **RNF05** | O código deve passar pelo Quality Gate do SonarQube (sem vulnerabilidades críticas). | Qualidade |

---

## 💬 Mensagens Esperadas (UX e API)

| Código | Tipo | Mensagem |
|---|---|---|
| **201** | Sucesso | ✅ Usuário cadastrado com sucesso. |
| **400** | Erro de validação | ⚠️ Dados inválidos. Verifique os campos obrigatórios. |
| **400** | E-mail duplicado | ⚠️ O e-mail informado já está cadastrado. |
| **400** | Senha fraca | ⚠️ A senha deve ter pelo menos 8 caracteres, uma letra maiúscula, uma minúscula e um número. |
| **422** | Erro de formato | ⚠️ E-mail inválido. Informe um e-mail válido. |
| **500** | Erro interno | ❌ Ocorreu um erro no servidor. Tente novamente mais tarde. |