🔗 **Contexto e Regras de Negócio:** [Ver documentação do Módulo de Cadastro e Autenticação](./Módulo:-Cadastro-e-Autenticação)

---

## ⚙️ Testes de API (Backend)

```gherkin
# language: pt
Funcionalidade: Cadastro de Novo Usuário
  Para permitir que novos usuários acessem o sistema
  Eu, como um cliente de API,
  Quero enviar dados válidos para o endpoint de cadastro
  Para criar uma nova conta e receber os detalhes do usuário criado.
```

### ID: CT-API-001

- **Título:** Cadastro de usuário com todos os campos válidos
- **Pré-condições:** E-mail do usuário não deve estar cadastrado na base

```gherkin
  @limparUsuarios
  Cenário: CT-API-001 - Cadastro de usuário com todos os campos válidos
    Dado que eu tenho os seguintes dados para o novo usuário
      """
      {
        "nome": "Matheus Filipe do Nascimento Pereira",
        "email": "matheusfnpereira@gmail.com",
        "senha": "Ab123456"
      }
      """
    Quando o cliente faz uma requisição POST para "/api/autenticacao/cadastro"
    Então o status da resposta deve ser 201
    E o corpo da resposta deve conter o campo "id"
    E o campo "email" na resposta deve ser "matheusfnpereira@gmail.com"
```

_Autor: Catherine Aussourd_

### ID: CT-API-002

- **Título:** Tentativa de cadastro com email duplicado
- **Pré-condições:** E-mail do usuário deve estar cadastrado na base

```gherkin
  @limparUsuarios
  Cenário: CT-API-002 - Tentativa de cadastro com email duplicado
    Dado que já existe um usuário cadastrado com nome "Matheus Filipe do Nascimento Pereira" e email "matheusfnpereira@gmail.com"
    E que eu tenho os seguintes dados para o novo usuário
      """
      {
        "nome": "Matheus Filipe do Nascimento Pereira",
        "email": "matheusfnpereira@gmail.com",
        "senha": "Ab123456"
      }
      """
    Quando o cliente faz uma requisição POST para "/api/autenticacao/cadastro"
    Então o status da resposta deve ser 409
    E o campo "titulo" na resposta deve ser "Conflito de Dados"
    E o campo "mensagem" na resposta deve ser "O e-mail: matheusfnpereira@gmail.com já está cadastrado."
    E o campo "rota" na resposta deve ser "/api/autenticacao/cadastro"
    E o corpo da resposta deve conter o campo "dataHora"
```

_Autor: Catherine Aussourd_

### ID: CT-API-003

- **Título:** Tentativa de cadastro com campos inválidos
- **Pré-condições:** Nenhuma

```gherkin
  Cenário: CT-API-003 - Tentativa de cadastro com campos inválidos
    Dado que eu tenho os seguintes dados para o novo usuário
      """
      {
        "nome": "Matheus",
        "email": "email.invalido@",
        "senha": "senha_invalida"
      }
      """
    Quando o cliente faz uma requisição POST para "/api/autenticacao/cadastro"
    Então o status da resposta deve ser 422
    E o campo "erro.titulo" na resposta deve ser "Dados Inválidos"
    E o campo "erro.mensagem" na resposta deve ser "Um ou mais campos estão inválidos."
    E o campo "erro.rota" na resposta deve ser "/api/autenticacao/cadastro"
    E o corpo da resposta deve conter o campo "erro.dataHora"
    E o corpo da resposta deve conter o campo "erros"
    E o campo "erros.campo" deve conter o item "email"
    E o campo "erros.mensagem" deve conter o item "O formato do e-mail é inválido."
    E o campo "erros.campo" deve conter o item "senha"
    E o campo "erros.mensagem" deve conter o item "A senha deve ter no mínimo 8 caracteres, contendo ao menos uma letra maiúscula, uma minúscula e um número."
```

_Autor: Catherine Aussourd_

### ID: CT-API-004

- **Título:** Validar campos obrigatórios
- **Pré-condições:** Nenhuma

```gherkin
  Cenário: CT-API-004 - Validar campos obrigatórios
    Dado que eu tenho os seguintes dados para o novo usuário
      """
      {
        "nome": "",
        "email": "",
        "senha": ""
      }
      """
    Quando o cliente faz uma requisição POST para "/api/autenticacao/cadastro"
    Então o status da resposta deve ser 422
    E o campo "erro.titulo" na resposta deve ser "Dados Inválidos"
    E o campo "erro.mensagem" na resposta deve ser "Um ou mais campos estão inválidos."
    E o campo "erro.rota" na resposta deve ser "/api/autenticacao/cadastro"
    E o corpo da resposta deve conter o campo "erro.dataHora"
    E o corpo da resposta deve conter o campo "erros"
    E o campo "erros.campo" deve conter o item "email"
    E o campo "erros.mensagem" deve conter o item "O e-mail é obrigatório."
    E o campo "erros.campo" deve conter o item "senha"
    E o campo "erros.mensagem" deve conter o item "A senha deve ter no mínimo 8 caracteres, contendo ao menos uma letra maiúscula, uma minúscula e um número."
    E o campo "erros.campo" deve conter o item "senha"
    E o campo "erros.mensagem" deve conter o item "A senha é obrigatória."
    E o campo "erros.campo" deve conter o item "nome"
    E o campo "erros.mensagem" deve conter o item "O nome é obrigatório."
```

_Autor: Catherine Aussourd_

---

## 💻 Testes E2E (Frontend / Interface)

```gherkin
# language: pt
Funcionalidade: Cadastro de Usuário
  Como um novo usuário do sistema
  Eu quero me cadastrar com sucesso
  Para poder acessar a minha conta

  Contexto:
    Dado que estou na página de cadastro
```

### ID: CT-E2E-001

- **Título:** Cadastro bem-sucedido com dados válidos
- **Pré-condições:** E-mail do usuário não deve estar cadastrado na base

```gherkin
  @cadastro
  Cenário: CT-E2E-001 - Cadastro bem-sucedido com dados válidos
    Dado que estou na página de cadastro
    Quando preencho "MATHEUS FILIPE DO NASCIMENTO PEREIRA", o email gerado, e senhas "Ab123456" e "Ab123456"
    E clico no botão "Cadastrar"
    Então deve ser exibido um dialog de "sucesso" com título "Cadastro realizado com sucesso!"
    E a mensagem do dialog deve conter "O usuário MATHEUS FILIPE DO NASCIMENTO PEREIRA foi cadastrado"
```

_Autor: Ilka Fernanda Berenguer Paz e Catherine Aussourd_

### ID: CT-E2E-002

- **Título:** Tentativa de cadastro com email duplicado
- **Pré-condições:** E-mail do usuário deve estar cadastrado na base

```gherkin
  @cadastro
  Cenário: CT-E2E-002 - Tentativa de cadastro com email duplicado
    Dado que realizo um cadastro com sucesso com nome padrão, email gerado e a senha padrão
    E que estou na página de cadastro
    Quando tento me cadastrar novamente com o mesmo email gerado
    Então deve ser exibido um dialog de "erro" com título "Conflito de Dados"
    E a mensagem do dialog deve conter "O e-mail: {email} já está cadastrado."
```

_Autor: Ilka Fernanda Berenguer Paz e Catherine Aussourd_

### ID: CT-E2E-003

- **Título:** Validação de formato de dados inválidos
- **Pré-condições:** Nenhuma

```gherkin
  @cadastro
  Cenário: CT-E2E-003 - Validação de formato de dados inválidos
    Quando preencho o formulário de cadastro com
      | nome    | email           | senha          | confirmar_senha |
      | Matheus | email.invalido@ | senha_invalida | senha_invalida2 |
    Então deve ser exibida a mensagem de erro "Formato de e-mail inválido." no campo "email"
    E deve ser exibida a mensagem de erro "A senha não atende aos requisitos mínimos." no campo "senha"
    E deve ser exibida a mensagem de erro "As senhas não conferem." no campo "confirmar-senha"
    E o botão "Cadastrar" deve estar "desabilitado"
```

_Autor: Ilka Fernanda Berenguer Paz e Catherine Aussourd_

### ID: CT-E2E-004

- **Título:** Validação de campos obrigatórios
- **Pré-condições:** Nenhuma

```gherkin
  @cadastro
  Cenário: CT-E2E-004 - Validação de campos obrigatórios
    Quando preencho o formulário de cadastro com
      | nome | email | senha | confirmar_senha |
      |      |       |       |                 |
    Então deve ser exibida a mensagem de erro "Este campo é obrigatório." no campo "nome"
    E deve ser exibida a mensagem de erro "Este campo é obrigatório." no campo "email"
    E deve ser exibida a mensagem de erro "Este campo é obrigatório." no campo "senha"
    E deve ser exibida a mensagem de erro "Este campo é obrigatório." no campo "confirmar-senha"
    E o botão "Cadastrar" deve estar "desabilitado"
```

_Autor: Ilka Fernanda Berenguer Paz_

---

## 🧑‍💻 Execução de Testes Manuais e Evidências

### CT-E2E-001: Cadastro bem-sucedido com dados válidos

- **Status:** ✅ Passou | **Responsável:** Alexandre Orlando Gracio
<details>
<summary>📸 <b>Ver Evidências (Clique para expandir)</b></summary>
<br>

_Passo 1: Preenchimento dos dados_
<br>
<img width="1024" alt="1" src="https://github.com/user-attachments/assets/fcf55475-e3c3-415f-98c5-2768afe50fad" />
<br><br>

_Passo 2: Modal de sucesso_
<br>
<img width="1024" alt="2" src="https://github.com/user-attachments/assets/31d5b375-8002-4c7d-bf0d-72542b7232e6" />

_Passo 3: Redirecionado para a tela de Login após apertar no OK do Modal de sucesso_
<br>
<img width="1024" alt="3" src="https://github.com/user-attachments/assets/eaaed3fc-e1ac-40b5-aeb3-57d4d059b961" />

</details>

---

### CT-E2E-002: Tentativa de cadastro com email duplicado

- **Status:** ✅ Passou | **Responsável:** Alexandre Orlando Gracio
<details>
<summary>📸 <b>Ver Evidências (Clique para expandir)</b></summary>
<br>

_Passo 1: Preenchimento com e-mail já cadastrado_
<br>
<img width="1024" height="518" alt="4" src="https://github.com/user-attachments/assets/781f956f-3430-4cc8-abc7-2d9063ba8e87" />
<br><br>

_Passo 2: Modal de erro exibido (Conflito de Dados)_
<br>
<img width="1024" height="516" alt="5" src="https://github.com/user-attachments/assets/1fe9bf3a-a869-43ef-9438-533142e4b270" />

</details>

---

### CT-E2E-003: Validação de formato de dados inválidos

- **Status:** ✅ Passou | **Responsável:** Alexandre Orlando Gracio
<details>
<summary>📸 <b>Ver Evidências (Clique para expandir)</b></summary>
<br>

_Evidência: Mensagens de erro de validação nos campos de formato_
<br>
<img width="1024" height="518" alt="6" src="https://github.com/user-attachments/assets/bcac88c9-28c1-4830-959a-5717a2008cd9" />

</details>

---

### CT-E2E-004: Validação de campos obrigatórios

- **Status:** ✅ Passou | **Responsável:** Alexandre Orlando Gracio
<details>
<summary>📸 <b>Ver Evidências (Clique para expandir)</b></summary>
<br>

_Evidência: Alertas de campo obrigatório e botão desabilitado_
<br>
<img width="1024" height="516" alt="7" src="https://github.com/user-attachments/assets/ea5a26f0-7b36-44ab-9260-efa53fc581b1" />

</details>
