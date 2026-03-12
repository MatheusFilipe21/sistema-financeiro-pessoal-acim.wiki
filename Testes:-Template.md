🔗 **Contexto e Regras de Negócio:** [Ver documentação do Módulo de NOME_DO_MODULO](./Módulo:-NOME_DO_MODULO)

---

## ⚙️ Testes de API (Backend)

```gherkin
# language: pt
Funcionalidade: [Nome da Funcionalidade API]
  Para [objetivo da funcionalidade]
  Eu, como um cliente de API,
  Quero [ação que será executada]
  Para [resultado esperado].
```

### ID: CT-API-001
- **Título:** [Título descritivo do que está sendo testado]
- **Pré-condições:** [Condições necessárias antes do teste rodar, ou "Nenhuma"]

```gherkin
  @tag_do_teste
  Cenário: CT-API-001 - [Nome do Cenário]
    Dado que [condição inicial]
      """json
      {
        "campo": "valor"
      }
      """
    Quando o cliente faz uma requisição [METODO] para "[ROTA_DA_API]"
    Então o status da resposta deve ser [STATUS_CODE]
    E [outras validações do corpo da resposta]
```
_Autor: [Nome do Autor da API]_

---

## 💻 Testes E2E (Frontend / Interface)

```gherkin
# language: pt
Funcionalidade: [Nome da Funcionalidade E2E]
  Como um [tipo de usuário]
  Eu quero [ação desejada]
  Para [resultado/valor de negócio esperado]

  Contexto: [Opcional - Contexto inicial comum a todos os cenários]
    Dado que [condição inicial de navegação, ex: estou na página X]
```

### ID: CT-E2E-001
- **Título:** [Título descritivo do cenário frontend]
- **Pré-condições:** [Condições necessárias antes do teste rodar, ou "Nenhuma"]

```gherkin
  @tag_do_teste
  Cenário: CT-E2E-001 - [Nome do Cenário]
    Quando preencho o formulário com
      | campo_1 | campo_2 |
      | valor_1 | valor_2 |
    E clico no botão "[Nome do Botão]"
    Então deve ser exibida a mensagem "[Mensagem Esperada]"
    E [outras validações de tela]
```
_Autor: [Nome do Autor do E2E]_

---

## 🧑‍💻 Execução de Testes Manuais e Evidências

### CT-E2E-001: [Título descritivo do cenário frontend igual ao de cima]
- **Status:** ⏸️ Pendente *(ou ✅ Passou / ❌ Falhou)* | **Responsável:** [Nome do QA ou Testador]
<details>
<summary>📸 <b>Ver Evidências (Clique para expandir)</b></summary>
<br>

*Passo 1: [Breve descrição do que a imagem mostra, ex: Preenchimento do formulário]*
<br>
<img width="1024" alt="evidencia_1" src="COLE_A_URL_DA_IMAGEM_AQUI" />
<br><br>

*Passo 2: [Breve descrição do que a imagem mostra, ex: Modal de sucesso]*
<br>
<img width="1024" alt="evidencia_2" src="COLE_A_URL_DA_IMAGEM_AQUI" />

</details>

---

### CT-E2E-002: [Próximo cenário...]
- **Status:** ⏸️ Pendente | **Responsável:** [Nome do QA ou Testador]
<details>
<summary>📸 <b>Ver Evidências (Clique para expandir)</b></summary>
<br>

*(Execução manual pendente)*

</details>