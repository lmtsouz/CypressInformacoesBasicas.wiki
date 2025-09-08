Coloco como comandos básicos mas entenda que vai haver outros diversos e por isso é importante sempre na dúvida do que podemos usar consultar a própria documentação no site do cypress (https://www.cypress.io/):

cy.visit() Navega para uma URL específica. É o primeiro comando em muitos testes para garantir que a aplicação esteja em um estado conhecido.

cy.get() Seleciona um ou mais elementos do DOM usando um seletor CSS. É fundamental para interagir com os elementos da página.

cy.contains() Seleciona elementos que contêm um texto específico. Útil para encontrar elementos baseados em seu conteúdo visível.

cy.click() Clique em um elemento selecionado. Podem simular cliques simples ou cliques em regiões específicas.

cy.type() Digito texto em um elemento de entrada ou área de texto. Permite simular a entrada de dados pelo usuário.

cy.should() Faz afirmações sobre o estado de um elemento ou dados. Usado para verificar se um elemento existe, tem um texto específico, está visível, etc.

cy.request() Faz requisições HTTP (GET, POST, PUT, DELETE, etc.) para testar APIs. Permite enviar dados, verificar códigos de status e o corpo da resposta.

cy.intercept() Intercepta requisições de rede feitas pelo navegador. Permite simular respostas, executar requisições e verificar se chamadas específicas foram realizadas. Essencial para testes de API e para controlar o comportamento da rede em testes front-end.

cy.wait() Pausa a execução do teste por um tempo determinado ou até que uma requisição de rede (geralmente interceptada) seja concluída. Importante para lidar com operações assíncronas.

cy.clearCookies() Limpa todos os cookies do navegador. Útil para garantir um estado limpo entre os testes.

cy.clearLocalStorage() Limpa todos os dados do armazenamento local do navegador. Semelhante ao clearCookies, ajuda a isolar os testes.

cy.wrap() Envolve um objeto em um "assunto" do Cypress. Útil quando você tem dados que não são objetos DOM e quer usar comandos do Cypress neles.

cy.fixture() Carrega dados de arquivos fixture (geralmente JSON). Essencial para formulários populares, respostas simuladas de API ou ter dados de teste consistentes.

cy.trigger() Dispara um evento em um elemento DOM. Permite eventos simulados como mouseover, foco, desfoque, etc.

cy.invoke() Invoca um método ou propriedade em um elemento selecionado. Por exemplo, para chamar o método val() de uma entrada para obter seu valor.

cy.stub() Cria um stub (função simulada) que pode ser usado para substituir funções reais em testes. Útil para isolar partes do código e controlar o comportamento de dependências.

cy.spy() Cria um "spy" que observa chamadas de função sem modificar seu comportamento. Permite verificar se uma função foi chamada, mas algumas vezes e com quais argumentos.