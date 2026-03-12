🔗 **Contexto e Regras de Negócio:** [Ver documentação do Módulo de Cadastro e Autenticação](./Módulo:-Cadastro-e-Autenticação)

---

## ⚙️ Testes de API (Backend)

```gherkin
# language: pt
Funcionalidade: Recuperação de Senha
  Para permitir que usuários recuperem a senha
  Eu, como um cliente de API,
  Quero enviar dados para os endpoints de recuperação de senha.
  Para que eu possa recuperar o acesso à minha conta de forma segura.
```

### ID: CT-API-001

- **Título:** Recuperação de senha ao inserir um e-mail
- **Pré-condições:** E-mail do usuário deve estar cadastrado na base

```gherkin
  @limparUsuarios
  Cenário: CT-API-001 - Recuperação de senha ao inserir um e-mail
    Dado que já existe um usuário cadastrado com nome "Catherine Aussourd" e email "caatmarie@gmail.com"
    E que eu tenho o seguinte dado para recuperar senha
      """
      {
        "email": "caatmarie@gmail.com"
      }
      """
    Quando o cliente faz uma requisição POST para "/api/autenticacao/recuperar-senha"
    Então o status da resposta deve ser 204
    E o corpo da resposta deve ser vazio
```

_Autor: Catherine Aussourd_

### ID: CT-API-002

- **Título:** Validação de campo obrigatório para recuperação de senha
- **Pré-condições:** Nenhuma

```gherkin
  Cenário: CT-API-002 - Validação de campo obrigatório para recuperação de senha
    Dado que eu tenho o seguinte dado para recuperar senha
      """
      {
        "email": ""
      }
      """
    Quando o cliente faz uma requisição POST para "/api/autenticacao/recuperar-senha"
    Então o status da resposta deve ser 422
    E o campo "erro.titulo" na resposta deve ser "Dados Inválidos"
    E o campo "erro.mensagem" na resposta deve ser "Um ou mais campos estão inválidos."
    E o corpo da resposta deve conter o campo "erro.dataHora"
    E o campo "erro.rota" na resposta deve ser "/api/autenticacao/recuperar-senha"
    E o corpo da resposta deve conter o campo "erros"
    E o campo "erros.campo" deve conter o item "email"
    E o campo "erros.mensagem" deve conter o item "O e-mail é obrigatório."
```

_Autor: Catherine Aussourd_

---

## 💻 Testes E2E (Frontend / Interface)

```gherkin
# language: pt
Funcionalidade: Recuperar Senha
  Como um usuário do sistema
  Eu quero solicitar a recuperação da minha senha
  Para receber um link de redefinição por e-mail

  Contexto:
    Dado que estou na página de recuperar senha
```

### ID: CT-E2E-001

- **Título:** Solicitar envio do link com e-mail válido
- **Pré-condições:** E-mail do usuário deve estar cadastrado na base

```gherkin
  @recuperarSenha
  Cenário: CT-E2E-001 - Solicitar envio do link com e-mail válido
    Quando preencho com o email gerado
    E clico no botão "Enviar Link"
    Então deve ser exibido um dialog de "sucesso" com título "E-mail Enviado"
    E a mensagem deve conter o email gerado
    Quando clico no botão "Ok"
    Então devo ser direcionado para a página de "login"
```

_Autor: Alexandre Orlando Gracio_

### ID: CT-E2E-002

- **Título:** Validação de campo obrigatório para recuperação de senha
- **Pré-condições:** Nenhuma

```gherkin
  Cenário: CT-E2E-002 - Validação de campo obrigatório para recuperação de senha
    Quando preencho o formulário de recuperar senha com
      | email           |
      |                 |
    Então deve ser exibida a mensagem de erro "Este campo é obrigatório." no campo "email"
    E o botão "Enviar Link" deve estar "desabilitado"
```

_Autor: Alexandre Orlando Gracio_

### ID: CT-E2E-003

- **Título:** Bloquear envio do link enquanto o e-mail for inválido
- **Pré-condições:** Nenhuma

```gherkin
  @recuperarSenha
  Cenário: CT-E2E-003 - Bloquear envio do link enquanto o e-mail for inválido
    Quando preencho o formulário de recuperar senha com
      | email           |
      | email.invalido@ |
    Então deve ser exibida a mensagem de erro "Formato de e-mail inválido." no campo "email"
    E o botão "Enviar Link" deve estar "desabilitado"
```

_Autor: Alexandre Orlando Gracio_

---

## 🧑‍💻 Execução de Testes Manuais e Evidências

### CT-E2E-001: Solicitar envio do link com e-mail válido

- **Status:** ✅ Passou | **Responsável:** Ilka Fernanda Berenguer Paz
<details>
<summary>📸 <b>Ver Evidências (Clique para expandir)</b></summary>
<br>

_Evidência: Tela inicial_
<br>
<img width="1024" alt="1" src="https://github.com/user-attachments/assets/e5398b71-58b1-476a-93f9-49b9948fe4d9" />
<br><br>

_Evidência: Formulário preenchido_
<br>
<img width="1024" alt="2" src="https://github.com/user-attachments/assets/2041e269-d41b-48ef-be2f-502d75a7b024" />
<br><br>

_Evidência: Mensagem de Sucesso após o envio do formulário_
<br>
<img width="1024" alt="3" src="https://github.com/user-attachments/assets/6b9c673f-412f-4fc9-bf6d-96715a073395" />
<br><br>

_Evidência: Redirecionamento para tela de Login após o OK na Mensagem de Sucesso_
<br>
<img width="1024" alt="4" src="https://github.com/user-attachments/assets/a6ed0eef-d86f-452c-b5d5-870b5df2076b" />
<br><br>

_Evidência: Estrutura do e-mail com o link de Redefinição de Senha_
<br>
<img width="1024" alt="5" src="https://github.com/user-attachments/assets/667f9f33-7fcd-498f-b331-8ad1a64686ea" />

</details>

---

### CT-E2E-002: Validação de campo obrigatório para recuperação de senha

- **Status:** ⏸️ Pendente | **Responsável:**
<details>
<summary>📸 <b>Ver Evidências (Clique para expandir)</b></summary>
<br>

_(Execução manual pendente)_

</details>

---

### CT-E2E-003: Bloquear envio do link enquanto o e-mail for inválido

- **Status:** ⏸️ Pendente | **Responsável:**
<details>
<summary>📸 <b>Ver Evidências (Clique para expandir)</b></summary>
<br>

_(Execução manual pendente)_

</details>
