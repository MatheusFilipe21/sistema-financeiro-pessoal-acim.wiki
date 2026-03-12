🔗 **Contexto e Regras de Negócio:** [Ver documentação do Módulo de Cadastro e Autenticação](./Módulo:-Cadastro-e-Autenticação)

---

## ⚙️ Testes de API (Backend)

```gherkin
# language: pt
Funcionalidade: Redefinição de Senha
  Para permitir que usuários redefinam a senha
  Eu, como um cliente de API,
  Quero enviar dados para os endpoints de redefinição de senha.
  Para que eu possa recuperar o acesso à minha conta de forma segura.
```

### ID: CT-API-001

- **Título:** Redefinição de senha com campos válidos
- **Pré-condições:** E-mail do usuário deve estar cadastrado na base

```gherkin
  @limparUsuarios
  Cenário: CT-API-001 - Redefinição de senha com campos válidos
    Dado que já existe um usuário cadastrado com nome "Catherine Aussourd" e email "caatmarie@gmail.com"
    E que eu tenho o seguinte dado com o token gerado para o usuário de email "caatmarie@gmail.com" e a senha "Ab7654321"
    Quando o cliente faz uma requisição POST para "/api/autenticacao/redefinir-senha"
    Então o status da resposta deve ser 204
    E o corpo da resposta deve ser vazio
```

_Autor: Catherine Aussourd_

### ID: CT-API-002

- **Título:** Redefinição de senha com token inválido ou expirado
- **Pré-condições:** E-mail do usuário deve estar cadastrado na base

```gherkin
  Cenário: CT-API-002 - Redefinição de senha com token inválido ou expirado
    Dado que eu tenho o seguinte dado para redefinir senha
      """json
      {
        "token": "token_invalido",
        "senha": "Ab7654321"
      }
      """
    Quando o cliente faz uma requisição POST para "/api/autenticacao/redefinir-senha"
    Então o status da resposta deve ser 422
    E o campo "titulo" na resposta deve ser "Operação Não Permitida"
    E o campo "mensagem" na resposta deve ser "Token inválido ou expirado."
    E o corpo da resposta deve conter o campo "dataHora"
    E o campo "rota" na resposta deve ser "/api/autenticacao/redefinir-senha"
```

_Autor: Catherine Aussourd_

### ID: CT-API-003

- **Título:** Validar campos obrigatórios
- **Pré-condições:** E-mail do usuário deve estar cadastrado na base

```gherkin
  Cenário: CT-API-003 - Validar campos obrigatórios
    Dado que eu tenho o seguinte dado para redefinir senha
      """json
      {
        "token": "",
        "senha": ""
      }
      """
    Quando o cliente faz uma requisição POST para "/api/autenticacao/redefinir-senha"
    Então o status da resposta deve ser 422
    E o campo "erro.titulo" na resposta deve ser "Dados Inválidos"
    E o campo "erro.mensagem" na resposta deve ser "Um ou mais campos estão inválidos."
    E o corpo da resposta deve conter o campo "erro.dataHora"
    E o campo "erro.rota" na resposta deve ser "/api/autenticacao/redefinir-senha"
    E o corpo da resposta deve conter o campo "erros"
    E o campo "erros.campo" deve conter o item "token"
    E o campo "erros.mensagem" deve conter o item "O token é obrigatório"
    E o campo "erros.campo" deve conter o item "senha"
    E o campo "erros.mensagem" deve conter o item "A senha é obrigatória."
    E o campo "erros.mensagem" deve conter o item "A senha deve ter no mínimo 8 caracteres, contendo ao menos uma letra maiúscula, uma minúscula e um número."
```

_Autor: Catherine Aussourd_

---

## 💻 Testes E2E (Frontend / Interface)

```gherkin
# language: pt
Funcionalidade: Redefinir Senha
  Como um usuário com um token de recuperação válido
  Eu quero definir uma nova senha para minha conta
  Para que eu possa voltar a acessar o sistema com segurança

  Contexto: Obter o link de recuperação
    Dado que realizo um cadastro com sucesso com nome padrão, email gerado e a senha padrão
    E que solicitei a recuperação de senha para o email gerado
    E acesso o link de redefinição enviado por e-mail
```

### ID: CT-E2E-001

- **Título:** Redefinir senha com sucesso
- **Pré-condições:** O usuário deve acessar a página através de um link de redefinição válido

```gherkin
  @redefinirSenha
  Cenário: CT-E2E-001 - Redefinir senha com sucesso
    Quando preencho o formulário de redefinição com
      | senha         | confirmar_senha |
      | NovaSenha@123 | NovaSenha@123   |
    E clico no botão "Redefinir Senha"
    Então deve ser exibido um dialog de "sucesso" com título "Senha Alterada"
    E a mensagem do dialog deve conter "Sua senha foi redefinida com sucesso! Você já pode acessar sua conta."
    Quando clico no botão "Ok"
    Então devo ser direcionado para a página de "login"
```

_Autor: Alexandre Orlando Gracio_

### ID: CT-E2E-002

- **Título:** Redefinição de senha com token inválido ou expirado
- **Pré-condições:** Nenhuma

```gherkin
  @redefinirSenha
  Cenário: CT-E2E-002 - Redefinição de senha com token inválido ou expirado
    Dado que estou na tela de redefinição com token inválido
    Quando preencho o formulário de redefinição com
      | senha         | confirmar_senha |
      | NovaSenha@123 | NovaSenha@123   |
    E clico no botão "Redefinir Senha"
    Então deve ser exibido um dialog de "erro" com título "Operação Não Permitida"
    E a mensagem do dialog deve conter "Token inválido ou expirado."
```

_Autor: Alexandre Orlando Gracio_

### ID: CT-E2E-003

- **Título:** Validação de campos obrigatórios
- **Pré-condições:** O usuário deve acessar a página através de um link de redefinição válido

```gherkin
  @redefinirSenha
  Cenário: CT-E2E-003 - Validação de campos obrigatórios
    Quando preencho o formulário de redefinição com
      | senha | confirmar_senha |
      |       |                 |
    Então deve ser exibida a mensagem de erro "Este campo é obrigatório." no campo "senha"
    E deve ser exibida a mensagem de erro "Este campo é obrigatório." no campo "confirmar-senha"
    E o botão "Redefinir Senha" deve estar "desabilitado"
```

_Autor: Alexandre Orlando Gracio_

### ID: CT-E2E-004

- **Título:** Validação de senhas divergentes
- **Pré-condições:** O usuário deve acessar a página através de um link de redefinição válido

```gherkin
  @redefinirSenha
  Cenário: CT-E2E-004 - Validação de senhas divergentes
    Quando preencho o formulário de redefinição com
      | senha         | confirmar_senha |
      | NovaSenha@123 | OutraSenha@123  |
    Então deve ser exibida a mensagem de erro "As senhas não conferem." no campo "confirmar-senha"
    E o botão "Redefinir Senha" deve estar "desabilitado"
```

_Autor: Alexandre Orlando Gracio_

### ID: CT-E2E-005

- **Título:** Validação de senha fraca
- **Pré-condições:** O usuário deve acessar a página através de um link de redefinição válido

```gherkin
  @redefinirSenha
  Cenário: CT-E2E-005 - Validação de senha fraca
    Quando preencho o formulário de redefinição com
      | senha | confirmar_senha |
      | 123   | 123             |
    Então deve ser exibida a mensagem de erro "A senha não atende aos requisitos mínimos." no campo "senha"
    E o botão "Redefinir Senha" deve estar "desabilitado"
```

_Autor: Alexandre Orlando Gracio_

---

## 🧑‍💻 Execução de Testes Manuais e Evidências

### CT-E2E-001: Redefinir senha com sucesso

- **Status:** ⏸️ Pendente | **Responsável:**
<details>
<summary>📸 <b>Ver Evidências (Clique para expandir)</b></summary>
<br>

_(Execução manual pendente)_

</details>

---

### CT-E2E-002: Redefinição de senha com token inválido ou expirado

- **Status:** ⏸️ Pendente | **Responsável:**
<details>
<summary>📸 <b>Ver Evidências (Clique para expandir)</b></summary>
<br>

_(Execução manual pendente)_

</details>

---

### CT-E2E-003: Validação de campos obrigatórios

- **Status:** ⏸️ Pendente | **Responsável:**
<details>
<summary>📸 <b>Ver Evidências (Clique para expandir)</b></summary>
<br>

_(Execução manual pendente)_

</details>

---

### CT-E2E-004: Validação de senhas divergentes

- **Status:** ⏸️ Pendente | **Responsável:**
<details>
<summary>📸 <b>Ver Evidências (Clique para expandir)</b></summary>
<br>

_(Execução manual pendente)_

</details>

---

### CT-E2E-005: Validação de senha fraca

- **Status:** ⏸️ Pendente | **Responsável:**
<details>
<summary>📸 <b>Ver Evidências (Clique para expandir)</b></summary>
<br>

_(Execução manual pendente)_

</details>
