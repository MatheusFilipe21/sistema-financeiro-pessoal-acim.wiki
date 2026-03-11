🔗 **Contexto e Regras de Negócio:** [Ver documentação do Módulo de Cadastro e Autenticação](./Módulo:-Cadastro-e-Autenticação)

---

## ⚙️ Testes de API (Backend)

```gherkin
# language: pt
Funcionalidade: Login de usuário
  Para permitir que usuários autenticados acessem o sistema
  Eu, como um cliente de API,
  Quero enviar credenciais válidas para o endpoint de login
  Para receber um token de autenticação.
```

### ID: CT-API-001

- **Título:** Login com credenciais válidas retorna token
- **Pré-condições:** E-mail do usuário deve estar cadastrado na base

```gherkin
  @limparUsuarios
  Cenário: CT-API-001 - Login com credenciais válidas retorna token
    Dado que já existe um usuário cadastrado com nome "Alexandre Orlando Gracio" e email "aog@cesar.school"
    E que eu tenho os seguintes dados para o login do usuário
      """json
      {
        "email": "aog@cesar.school",
        "senha": "Ab123456"
      }
      """
    Quando o cliente faz uma requisição POST para "/api/autenticacao/login"
    Então o status da resposta deve ser 200
    E o corpo da resposta deve conter o campo "token"
```

_Autor: Alexandre Orlando Gracio e Catherine Aussourd_

### ID: CT-API-002

- **Título:** Login com e-mail em formato inválido retorna erro 422
- **Pré-condições:** Nenhuma

```gherkin
  Cenário: CT-API-002 - Login com e-mail em formato inválido retorna erro 422
    Dado que eu tenho os seguintes dados para o login do usuário
      """json
      {
        "email": "email.invalido@",
        "senha": "Ab123456"
      }
      """
    Quando o cliente faz uma requisição POST para "/api/autenticacao/login"
    Então o status da resposta deve ser 422
    E o campo "erro.titulo" na resposta deve ser "Dados Inválidos"
    E o campo "erro.mensagem" na resposta deve ser "Um ou mais campos estão inválidos."
    E o corpo da resposta deve conter o campo "erro.dataHora"
    E o campo "erro.rota" na resposta deve ser "/api/autenticacao/login"
    E o corpo da resposta deve conter o campo "erros"
    E o campo "erros.campo" deve conter o item "email"
    E o campo "erros.mensagem" deve conter o item "O formato do e-mail é inválido."
```

_Autor: Alexandre Orlando Gracio e Catherine Aussourd_

### ID: CT-API-003

- **Título:** Login com senha inválida retorna erro 401
- **Pré-condições:** E-mail do usuário deve estar cadastrado na base

```gherkin
  @limparUsuarios
  Cenário: CT-API-003 - Login com senha inválida retorna erro 401
    Dado que já existe um usuário cadastrado com nome "Alexandre Orlando Gracio" e email "aog@cesar.school"
    E que eu tenho os seguintes dados para o login do usuário
      """json
      {
        "email": "aog@cesar.school",
        "senha": "senha_invalida"
      }
      """
    Quando o cliente faz uma requisição POST para "/api/autenticacao/login"
    Então o status da resposta deve ser 401
    E o campo "titulo" na resposta deve ser "Falha na Autenticação"
    E o campo "mensagem" na resposta deve ser "E-mail ou senha inválidos."
    E o corpo da resposta deve conter o campo "dataHora"
    E o campo "rota" na resposta deve ser "/api/autenticacao/login"
```

_Autor: Alexandre Orlando Gracio e Catherine Aussourd_

### ID: CT-API-004

- **Título:** Login com campos vazios retorna erro 422
- **Pré-condições:** Nenhuma

```gherkin
  Cenário: CT-API-004 - Login com campos vazios retorna erro 422
    Dado que eu tenho os seguintes dados para o login do usuário
      """json
      {
        "email": "",
        "senha": ""
      }
      """
    Quando o cliente faz uma requisição POST para "/api/autenticacao/login"
    Então o status da resposta deve ser 422
    E o campo "erro.titulo" na resposta deve ser "Dados Inválidos"
    E o campo "erro.mensagem" na resposta deve ser "Um ou mais campos estão inválidos."
    E o corpo da resposta deve conter o campo "erro.dataHora"
    E o campo "erro.rota" na resposta deve ser "/api/autenticacao/login"
    E o corpo da resposta deve conter o campo "erros"
    E o campo "erros.campo" deve conter o item "email"
    E o campo "erros.mensagem" deve conter o item "O e-mail é obrigatório."
    E o campo "erros.campo" deve conter o item "senha"
    E o campo "erros.mensagem" deve conter o item "A senha é obrigatória."
```

_Autor: Alexandre Orlando Gracio e Catherine Aussourd_

---

## 💻 Testes E2E (Frontend / Interface)

```gherkin
# language: pt
Funcionalidade: Login de Usuário
  Como um usuário cadastrado do sistema,
  Eu quero fazer login com sucesso,
  Para poder acessar meu dashboard financeiro.

  Contexto:
    Dado que estou na página de login
```

### ID: CT-E2E-001

- **Título:** Login bem-sucedido com dados válidos
- **Pré-condições:** E-mail do usuário deve estar cadastrado na base

```gherkin
  @login
  Cenário: CT-E2E-001 - Login bem-sucedido com dados válidos
    Dado que realizo um cadastro com sucesso com nome padrão, email gerado e a senha padrão
    E que estou na página de login
    Quando preencho o email gerado e a senha padrão
    E clico no botão "Entrar"
    Então devo ser direcionado para a página de "dashboard"
```

_Autor: Ilka Fernanda Berenguer Paz_

### ID: CT-E2E-002

- **Título:** Login de usuário com e-mail inválido
- **Pré-condições:** Nenhuma

```gherkin
  Cenário: CT-E2E-002 - Login de usuário com e-mail inválido
    Quando preencho o formulário de login com
      | email           | senha    |
      | email.invalido@ | senha123 |
    Então deve ser exibida a mensagem de erro "Formato de e-mail inválido." no campo "email"
    E o botão "Entrar" deve estar "desabilitado"
```

_Autor: Ilka Fernanda Berenguer Paz_

### ID: CT-E2E-003

- **Título:** Login de usuário com senha inválida
- **Pré-condições:** E-mail do usuário deve estar cadastrado na base

```gherkin
  Cenário: CT-E2E-003 - Login de usuário com senha inválida
    Quando preencho o formulário de login com
      | email                      | senha    |
      | matheusfnpereira@gmail.com | 123456Ja |
    E clico no botão "Entrar"
    Então deve ser exibido um dialog de "erro" com título "Falha na Autenticação"
    E a mensagem do dialog deve conter "E-mail ou senha inválidos."
```

_Autor: Ilka Fernanda Berenguer Paz_

### ID: CT-E2E-004

- **Título:** Login com campos em branco
- **Pré-condições:** Nenhuma

```gherkin
  Cenário: CT-E2E-004 - Login com campos em branco
    Quando preencho o formulário de login com
      | email | senha |
      |       |       |
    Então deve ser exibida a mensagem de erro "Este campo é obrigatório." no campo "email"
    E deve ser exibida a mensagem de erro "Este campo é obrigatório." no campo "senha"
    E o botão "Entrar" deve estar "desabilitado"
```

_Autor: Ilka Fernanda Berenguer Paz_

---

## 🧑‍💻 Execução de Testes Manuais e Evidências

### CT-E2E-001: Login bem-sucedido com dados válidos

- **Status:** ✅ Passou | **Responsável:** Catherine Aussourd
<details>
<summary>📸 <b>Ver Evidências (Clique para expandir)</b></summary>
<br>

_Passo 1: Preenchimento dos dados na tela de Login_
<br>
<img width="1024" alt="1" src="https://github.com/user-attachments/assets/9c7b4416-589e-4e09-84d6-137ee544bb63" />
<br><br>

_Passo 2: Redirecionamento para o Dashboard_
<br>
<img width="1024" alt="2" src="https://github.com/user-attachments/assets/07545930-9db4-42c1-a5c9-33fdc0dcf1c1" />

</details>

---

### CT-E2E-002: Login de usuário com e-mail inválido

- **Status:** ✅ Passou | **Responsável:** Catherine Aussourd
<details>
<summary>📸 <b>Ver Evidências (Clique para expandir)</b></summary>
<br>

_Evidência: Alerta de formato de e-mail inválido na tela_
<br>
<img width="1024" alt="3" src="https://github.com/user-attachments/assets/4e4dd4a0-b653-4441-80ca-ec84190a4f16" />

</details>

---

### CT-E2E-003: Login de usuário com senha inválida

- **Status:** ✅ Passou | **Responsável:** Catherine Aussourd
<details>
<summary>📸 <b>Ver Evidências (Clique para expandir)</b></summary>
<br>

_Passo 1: Preenchimento dos dados com senha inválida_
<br>
<img width="1024" alt="4" src="https://github.com/user-attachments/assets/a9bac936-abc9-4878-bb23-ad0e9d97b206" />
<br><br>

_Passo 2: Modal de erro de Falha na Autenticação exibido_
<br>
<img width="1024" alt="5" src="https://github.com/user-attachments/assets/d7ffe1be-07bc-43f5-922f-6184f927b27b" />

</details>

---

### CT-E2E-004: Login com campos em branco

- **Status:** ✅ Passou | **Responsável:** Catherine Aussourd
<details>
<summary>📸 <b>Ver Evidências (Clique para expandir)</b></summary>
<br>

_Evidência: Alertas de campos obrigatórios e botão desabilitado_
<br>
<img width="1024" alt="6" src="https://github.com/user-attachments/assets/0714f391-0bec-4832-8f9e-7871d4363088" />

</details>
