# 🎓 Treinamento Backend: Módulo 1 - A Jornada do Dado

Bem-vindo ao desenvolvimento backend do **SFP-ACIM**. Este guia foi criado para iniciantes entenderem como a informação viaja desde a requisição do usuário até o banco de dados. 

No Spring Boot, trabalhamos com **camadas**. Cada uma tem uma responsabilidade única e protegida por testes específicos.



---

## 1. A Entidade (Model)
**O que é:** É a representação da tabela do banco de dados dentro do Java. É o "molde" de como a informação será salva.

### 📝 Conceitos Chave (Veja em `Pessoa.java`):
* **`@Entity` & `@Table`**: Avisam ao Spring: "Ei, crie uma tabela chamada 'pessoas' para mim".
* **`@Id` & `@GeneratedValue`**: Define a chave primária (UUID). Identificador único e imutável de cada registro.
* **`@Column(nullable = false)`**: Uma trava de segurança. Impede que o sistema salve dados incompletos.
* **Lombok (`@Getter`, `@Setter`)**: Anotações que geram o código repetitivo automaticamente.
* **Documentação (JavaDoc)**: Essencial para que o time entenda a regra de negócio sem precisar decifrar o código.

### 🧪 Proteção: Teste da Entidade (`PessoaTest.java`)
**Objetivo:** Garantir que o objeto Java é construído corretamente e que os atributos são inicializados conforme o esperado antes da persistência.

---

## 2. O Repositório (Repository)
**O que é:** É o "Garçom" do banco de dados. Você não escreve SQL complexo; você apenas pede o que quer através de interfaces.

### 📝 Conceitos Chave (Veja em `PessoaRepository.java`):
* **`extends JpaRepository`**: Dá superpoderes à interface (salvar, deletar e buscar dados pronto).
* **Query Methods (`findByUsuario`)**: O Spring gera o SQL automaticamente baseado no nome do método.

### 🧪 Proteção: Teste de Repositório (`PessoaRepositoryTest.java`)
**Tipo:** Teste de Integração.
* Utiliza um banco de dados em memória (H2) para validar as consultas SQL e as restrições (como nomes únicos) na prática.

---

## 3. O DTO (Data Transfer Object)
**O que é:** É uma "máscara" de segurança. Nunca expomos nossa Entidade real para a internet. O DTO filtra o que sai e valida o que entra.

### 📝 Conceitos Chave (Veja em `PessoaDTO.java`):
* **`record`**: Forma moderna e simplificada do Java para classes de transporte de dados.
* **`@Schema`**: Gera a documentação visual no **Swagger** para o time de Frontend.
* **`@NotBlank`**: Validação imediata. Rejeita nomes vazios antes mesmo de processar a requisição.

---

## 4. O Serviço (Service)
**O que é:** O cérebro do sistema. É aqui que moram as **Regras de Negócio**. O Service decide se uma operação é permitida.

### 📝 Conceitos Chave (Veja em `PessoaService.java`):
* **Lógica de Unicidade**: Verifica se o usuário já possui um registro com aquele nome (ignorando acentos e maiúsculas).
* **Isolamento de Dados**: Garante que um usuário nunca acesse dados de outro (Multi-tenancy).

### 🧪 Proteção: Teste de Serviço (`PessoaServiceTest.java`)
**Tipo:** Teste Unitário com **Mocks**.
* **`@Mock`**: Criamos "dublês" do banco de dados para testar apenas a lógica do cérebro, simulando erros e sucessos de forma controlada.

---

## 5. O Controlador (Controller)
**O que é:** A porta de entrada (API). Ele recebe as requisições da internet (HTTP) e as traduz para o Service.

### 📝 Conceitos Chave (Veja em `ContaController.java`):
* **`@RestController`**: Define que esta classe responde a requisições web via JSON.
* **Verbos HTTP**: `@PostMapping` (Criar), `@GetMapping` (Ler), `@PutMapping` (Atualizar) e `@DeleteMapping` (Excluir).
* **`ResponseEntity`**: Define o status da resposta (Ex: `201 Created` para sucesso ou `404 Not Found`).
* **`@Valid`**: Ativa as validações que colocamos no DTO (como o `@NotBlank`).

### 🧪 Proteção: Teste de Controlador (`ContaControllerTest.java`)
**Tipo:** Teste de Camada Web (`MockMvc`).
* **Objetivo:** Validar o "Contrato". Não testamos o banco de dados aqui, mas sim se a rota está correta, se o JSON é aceito e se o status HTTP retornado é o esperado (ex: erro 400 se faltar o nome).

---

## 💡 Resumo da Hierarquia de Testes

| Teste | O que valida? | Analogia |
| :--- | :--- | :--- |
| **Model Test** | A estrutura do dado | "A ficha de cadastro tem os campos certos?" |
| **Repository Test** | A persistência no banco | "O arquivo consegue guardar e achar a ficha?" |
| **Service Test** | A lógica de negócio | "O gerente permite este cadastro conforme as regras?" |
| **Controller Test** | A porta de entrada | "O guichê de atendimento entende o que o cliente pede?" |

---

# 🎓 Treinamento Backend: Módulo 2 - Guia de Execução (O Passo a Passo)

Este módulo é o seu "mapa de navegação". Sempre que receber uma nova tarefa no backend (como criar a gestão de Categorias ou Transações), siga rigorosamente esta ordem de construção. Usaremos a funcionalidade **Pessoa** como nosso gabarito oficial de comparação.



---

## 🛠️ Passo 1: Criar a Entidade (Model)
Tudo começa na definição do dado e sua representação no banco de dados.
1.  **Ação:** Crie a classe no pacote `models`.
2.  **O que observar:** Analise o arquivo `Pessoa.java`.
    * Use `@Entity` e `@Table`.
    * Defina campos obrigatórios com `@Column(nullable = false)`.
    * **Documentação:** Use JavaDoc (`/** ... */`) no topo da classe para explicar o papel daquela entidade no sistema.

---

## 🧪 Passo 2: Testar a Entidade
Antes de avançar, garanta que o objeto se comporta como esperado em memória.
1.  **Ação:** Crie a classe de teste no diretório `src/test/java/.../models`.
2.  **O que observar:** Analise `PessoaTest.java`.
3.  **Regra de Ouro:** Não perca tempo testando o que o Lombok faz (getters/setters). **Foque em testar Construtores Customizados** e se os valores padrão (como o booleano `titular`) iniciam corretamente.

---

## 📦 Passo 3: Criar o Repositório (Repository)
Defina como o dado será acessado no banco através de interfaces.
1.  **Ação:** Crie uma `interface` no pacote `repositories` estendendo `JpaRepository`.
2.  **O que observar:** Analise `PessoaRepository.java`. Se precisar buscar por algo que não seja o ID (ex: buscar por usuário), declare o método aqui.

---

## 🧪 Passo 4: Testar o Repositório
Nesta camada, só testamos o que nós "escrevemos" manualmente.
1.  **Ação:** Crie o teste no diretório de testes de `repositories`.
2.  **O que observar:** Analise `PessoaRepositoryTest.java`.
3.  **Regra de Ouro:** **Só é necessário criar testes para métodos implementados por você** (como o `findByUsuario`). Não teste métodos padrão como `save()` ou `findById()`. Use o `TestEntityManager` para preparar o cenário do teste.

---

## 🧠 Passo 5: Criar o Serviço (Service)
Aqui é onde você escreve as "leis" do sistema (Regras de Negócio).
1.  **Ação:** Crie a classe no pacote `services` e anote com `@Service`.
2.  **O que observar:** Analise `PessoaService.java`.
3.  **Lógica:** Foque em validações (ex: "Já existe esse nome?") e tratamentos de erro. Use métodos privados para conversão de DTO/Entidade e para centralizar salvamentos com tratamento de exceções de banco.

---

## 🧪 Passo 6: Testar o Serviço (Mocks)
Garanta que as regras de negócio estão blindadas sem precisar ligar o banco de dados real.
1.  **Ação:** Crie o teste usando `@ExtendWith(MockitoExtension.class)`.
2.  **O que observar:** Analise `PessoaServiceTest.java`.
3.  **Como fazer:** Use `@Mock` para as dependências e `@InjectMocks` para o serviço. Foque em testar os **cenários de erro** (ex: lançar exceção ao tentar duplicar nome) e os **cenários de sucesso**.

---

## 🛡️ Passo 7: Criar DTOs e Controlador (Controller)
A etapa final para expor a funcionalidade para o Frontend através da internet.
1.  **DTOs:** Crie os `records` no pacote `dtos`. Analise `CriarAtualizarPessoaDTO.java` para ver o uso de `@NotBlank` e documentação do Swagger (`@Schema`).
2.  **Controller:** Crie o controlador. Analise `ContaController.java`. Use as anotações `@Operation` para documentar cada endpoint.
3.  **Teste de Controller:** Valide se as rotas respondem os códigos HTTP corretos (201 para criado, 404 para não encontrado, 400 para erro de validação).

---

## ⚖️ Checklist de "Pronto" (Definition of Done)
Antes de abrir um Pull Request, compare seu trabalho com o exemplo de **Pessoa**:
* [ ] Minha entidade tem JavaDoc explicativo?
* [ ] Meus testes de repositório cobrem apenas as queries customizadas?
* [ ] Meu serviço trata duplicidade e nomes vazios (trim)?
* [ ] Meus DTOs estão validando campos obrigatórios com `@NotBlank`?
* [ ] Meus endpoints estão documentados com `@Tag` e `@Operation`?

> **DICA:** Siga exatamente esta ordem: **Entidade -> Repositório -> Serviço -> Controller**. Se você tentar criar o Controller antes do Service, terá muita dificuldade em testar e acabará criando código bagunçado.