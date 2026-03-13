### 🌐 O Escopo do Projeto: Por que "WEB"?

Para quem nunca programou, a primeira coisa a entender é onde o nosso sistema "mora". O SFP-ACIM é uma aplicação **WEB**. 

Imagine o funcionamento de um restaurante:
1. **O Cliente (Navegador/Front-end):** É você sentado na mesa, lendo o cardápio e fazendo o pedido pelo celular ou computador.
2. **A Cozinha (Back-end):** Fica escondida. Ela recebe o seu pedido, processa, calcula o valor e prepara a comida.
3. **A Despensa (Banco de Dados):** É onde a cozinha guarda e busca os ingredientes (os seus dados financeiros).

Nós escolhemos o escopo Web porque ele é universal. O usuário não precisa instalar um programa pesado ou usar um pendrive; basta abrir o Google Chrome, digitar o endereço do sistema e acessar suas finanças de qualquer lugar.

### 📦 A Arquitetura: Por que um "Monorepo"?

Na programação, o código-fonte fica guardado em pastas chamadas "Repositórios". Em grandes empresas, é comum ter a "cozinha" em um repositório, o "salão" em outro e a "despensa" em um terceiro (Polyrepo). Isso dá muito trabalho para sincronizar.

Para o SFP-ACIM, escolhemos a estratégia de **Monorepo** (Repositório Único).
* **O que é:** Colocamos o Front-end, o Back-end e os códigos de Teste exatamente dentro da mesma "pasta principal". 
* **Por que escolhemos isso?** Para facilitar a vida do iniciante. Com um único comando de download (`git clone`), o novo membro da equipe baixa o sistema inteiro de uma vez só. Além disso, fica muito mais fácil entender como o projeto se conecta quando você consegue ver todas as peças lado a lado.

### 🛠️ O Arsenal de Trabalho: Entendendo as IDEs

Para escrever código, não usamos o Bloco de Notas ou o Word. Usamos ferramentas chamadas **IDEs** (Ambientes de Desenvolvimento Integrados). Pense numa IDE como uma "oficina mecânica" completa: ela não só tem o espaço para escrever, mas tem botões que revisam o seu texto, apontam erros de gramática antes de você salvar e até autocompletam palavras.

Cada área da programação tem suas "oficinas" favoritas:

* **Para o Back-end (Java):** O mercado utiliza muito o **Eclipse** ou o **NetBeans**. O Java é uma linguagem muito poderosa e cheia de regras rígidas de segurança estrutural. Essas IDEs são robustas e atuam como "fiscais", ajudando o programador a não esquecer nenhuma regra do Java enquanto escreve as lógicas financeiras.
* **Para Qualidade e Testes Automáticos (E2E):** Como usamos a linguagem Python para criar o "robô" que testa a tela do sistema (Selenium), a IDE mais famosa é o **PyCharm**. Ela é construída especificamente para Python, o que significa que ela já vem configurada de fábrica para rodar nossos scripts de teste com um simples clique no botão verde de "Play".

> **Nota para o nosso projeto:** Apesar de existirem essas ferramentas separadas, no SFP-ACIM nós empacotamos tudo para rodar dentro do **VS Code** (usando os DevContainers). Assim, o iniciante tem a experiência de usar todas essas linguagens sem precisar instalar o Eclipse ou o PyCharm separadamente no computador dele!