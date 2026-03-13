# 🎓 Treinamento Geral: O Mapa do Projeto SFP-ACIM

Bem-vindo(a)! Antes de colocarmos a mão no código, precisamos construir a sua base. Este treinamento foi desenhado para quem está começando do zero. Vamos entender como o nosso sistema funciona, quem faz o quê no nosso time e quais ferramentas usamos em cada área.

---

## 1. O Escopo do Projeto: Por que "WEB"?

Para quem nunca programou, a primeira coisa a entender é onde o nosso sistema "mora". O SFP-ACIM é uma aplicação **WEB**.

Imagine o funcionamento de um restaurante:

1. **O Cliente (Navegador/Front-end):** É você sentado na mesa, lendo o cardápio e fazendo o pedido pelo celular ou computador.
2. **A Cozinha (Back-end):** Fica escondida. Ela recebe o seu pedido, processa, calcula o valor e prepara a comida.
3. **A Despensa (Banco de Dados):** É onde a cozinha guarda e busca os ingredientes (os seus dados financeiros).

Nós escolhemos o escopo Web porque ele é universal. O usuário não precisa instalar um programa pesado ou usar um pendrive; basta abrir o Google Chrome, digitar o endereço do sistema e acessar suas finanças de qualquer lugar.

---

## 2. A Arquitetura: Por que um "Monorepo"?

Na programação, o código-fonte fica guardado em pastas chamadas "Repositórios". Em grandes empresas, é comum ter a "cozinha" em um repositório, o "salão" em outro e a "despensa" em um terceiro (Polyrepo). Isso dá muito trabalho para sincronizar.

Para o SFP-ACIM, escolhemos a estratégia de **Monorepo** (Repositório Único).

- **O que é:** Colocamos o Front-end, o Back-end e os códigos de Teste exatamente dentro da mesma "pasta principal".
- **Por que escolhemos isso?** Para facilitar a vida do iniciante. Com um único comando de download (`git clone`), o novo membro da equipe baixa o sistema inteiro de uma vez só. Além disso, fica muito mais fácil entender como o projeto se conecta quando você consegue ver todas as peças lado a lado.

---

## 3. O Arsenal de Trabalho: Entendendo as IDEs

Para escrever código, não usamos o Bloco de Notas ou o Word. Usamos ferramentas chamadas **IDEs** (Ambientes de Desenvolvimento Integrados). Pense numa IDE como uma "oficina mecânica" completa: ela não só tem o espaço para escrever, mas tem botões que revisam o seu texto, apontam erros de gramática antes de você salvar e até autocompletam palavras.

Cada área da programação tem suas "oficinas" favoritas:

- **Para o Back-end (Java):** O mercado utiliza muito o **Eclipse** ou o **NetBeans**. O Java é uma linguagem muito poderosa e cheia de regras rígidas de segurança estrutural. Essas IDEs são robustas e atuam como "fiscais", ajudando o programador a não esquecer nenhuma regra do Java enquanto escreve as lógicas financeiras.
- **Para Qualidade e Testes Automáticos (E2E):** Como usamos a linguagem Python para criar o "robô" que testa a tela do sistema (Selenium), a IDE mais famosa é o **PyCharm**. Ela é construída especificamente para Python, o que significa que ela já vem configurada de fábrica para rodar nossos scripts de teste com um simples clique no botão verde de "Play".

> **Nota para o nosso projeto:** Apesar de existirem essas ferramentas separadas, no SFP-ACIM nós empacotamos tudo para rodar dentro do **VS Code** (usando os DevContainers). Assim, o iniciante tem a experiência de usar todas essas linguagens sem precisar instalar o Eclipse ou o PyCharm separadamente no computador dele!

---

## 4. Quem é Quem? (Papéis de Desenvolvimento)

Criar um sistema não é trabalho para uma pessoa só. Cada profissional tem uma especialidade:

- **Desenvolvedor Front-end:** Constrói a interface. É quem cria a tela bonita de "Nova Despesa" e os gráficos.
- **Desenvolvedor Back-end:** Constrói o "motor". É quem escreve a matemática e as regras de segurança invisíveis ao usuário.
- **Desenvolvedor Full Stack:** O "faz-tudo". Domina tanto a interface quanto o motor (Front e Back).
- **QA (Quality Assurance):** O inspetor de qualidade. É quem cria testes e robôs para tentar encontrar erros no sistema e reportar, garantindo que ele não tenha falhas.
- **DevOps / Infraestrutura:** O engenheiro de logística. Configura os servidores para o sistema rodar na internet.
- **Tech Lead (Líder Técnico):** O arquiteto-chefe que guia as decisões tecnológicas da equipe.

---

## 5. Conceitos Gerais: O Básico do Básico

Antes das ferramentas específicas, entenda estes três pilares:

- **Linguagem de Programação:** É o vocabulário usado para dar ordens ao computador (ex: Java, Python, JavaScript).
- **Framework:** Uma "casa pré-fabricada". Em vez de construir a fundação do zero usando a linguagem pura, o framework te dá a estrutura pronta.
- **API (Application Programming Interface):** É o nosso "garçom". O Front-end chama a API, faz o pedido, e a API vai até o Back-end buscar a informação para devolver na tela.

---

## 6. Trilha de Back-end (O Cérebro)

🎯 **Foco de Atuação:** Desenvolvedores (Back-end e Full Stack).
👀 _O que o QA precisa saber aqui?_ O QA precisa ter uma noção básica de como as APIs funcionam para conseguir testar os retornos do servidor.

Aqui é onde moram as regras do negócio e a segurança do sistema.

- **Java (A Linguagem):** É uma linguagem super robusta e segura.
  - 👉 _Atividade:_ Acesse o [W3Schools - Java](https://www.w3schools.com/java/) e faça os capítulos iniciais (até "Variables").
- **Spring Boot (O Framework):** É a nossa "casa pré-fabricada" do Java, que facilita a criação das APIs.
- **Testes Unitários:** Códigos que testam o nosso próprio código para provar que os cálculos funcionam.
- **Banco de Dados (PostgreSQL):** Onde os dados são salvos, funcionando como planilhas conectadas.
  - 👉 _Atividade:_ Aprenda a brincar com dados no [W3Schools - SQL](https://www.w3schools.com/sql/) (comandos `SELECT`, `INSERT`, `UPDATE`).

---

## 7. Trilha de Front-end (A Interface)

🎯 **Foco de Atuação:** Desenvolvedores (Front-end e Full Stack).
👀 _O que o QA precisa saber aqui?_ O QA precisa entender o esqueleto (HTML/CSS) para conseguir ensinar o robô de testes a encontrar os botões corretos na tela.

A web tradicional é construída em cima de uma "trindade":

- **HTML (O Esqueleto):** Define onde vai ter texto, imagem ou botão.
- **CSS (A Roupa):** Dá as cores e embeleza tudo.
- **JavaScript (O Músculo):** Faz o botão agir quando clicado.
  - 👉 _Atividade:_ Faça a introdução de [HTML](https://www.w3schools.com/html/), [CSS](https://www.w3schools.com/css/) e [JavaScript](https://www.w3schools.com/js/) no W3Schools.
- **Angular (O Framework):** Nossa ferramenta para organizar o Front-end de forma inteligente.
- **TypeScript:** Um JavaScript "com superpoderes" e regras mais rígidas.

---

## 8. Trilha de Infraestrutura (A Logística)

🎯 **Foco de Atuação:** DevOps e Tech Lead (para configuração avançada).
👀 _O que Desenvolvedores e QAs precisam saber aqui?_ Ambos precisam do básico desta trilha para conseguirem "ligar" o projeto em seus próprios computadores.

- **Docker (As Caixas Isoladas):** Empacota o código em "contêineres" virtuais para garantir que, se rodar na sua máquina, rodará em qualquer lugar.
- **Docker Compose (O Maestro):** Ferramenta que liga o Banco, o Back-end e o Front-end de uma só vez na sua máquina.
- **Pipeline CI/CD (GitHub Actions):** Nossa "esteira de fábrica" que testa o código automaticamente sempre que enviamos uma alteração.

---

## 9. Trilha de QA (Qualidade e Testes Automatizados)

🎯 **Foco de Atuação:** Analistas de Qualidade (QA).
👀 _O que o Desenvolvedor precisa saber aqui?_ O Desenvolvedor precisa entender como o robô do QA funciona para conseguir ler os relatórios de erro e corrigir os bugs encontrados.

O QA garante que o usuário não encontre problemas, criando códigos que simulam pessoas usando o sistema.

- **A Pirâmide de Testes:** É o conceito de dividir nossos testes. Na base, testes unitários rápidos. No meio, Testes de API (para checar rotas e segurança). No topo, testes E2E (simulando o clique do usuário na tela).
- **Python (A Linguagem):** Escolhida por ter uma leitura fluida e ser perfeita para scripts rápidos de automação.
  - 👉 _Atividade:_ Acesse o [W3Schools - Python](https://www.w3schools.com/python/) e faça a introdução para entender a sintaxe simples e direta da linguagem.
- **Selenium (O Motorista Virtual):** Ferramenta que "pega no volante" do navegador, abrindo o Chrome e clicando nos botões sozinha.
- **Behave / BDD:** Técnica onde escrevemos os testes em linguagem humana (Gherkin). Exemplo: `DADO QUE o usuário está na tela de login, QUANDO digitar a senha errada, ENTÃO mostre "Acesso Negado"`.