Asserções de Igualdade e Comparação
.should('equal', valor): Verifica se o valor é estritamente igual a outro
.should('eq', valor): Similar a 'equal', mas pode ser usado para números e outros tipos de dados.
.should('deep.equal', objeto): Verifica se um objeto tem as mesmas propriedades e valores que outro objeto. Útil para comparar arrays e objetos complexos.
.should('have.length', numero): Verifica se um elemento (como um array ou uma lista de elementos) tem um determinado número de itens.
.should('be.gt', valor): Verifica se o valor é greater than (maior que) outro valor.
.should('be.lt', valor): Verifica se o valor é less than (menor que) outro valor.
.should('be.gte', valor): Verifica se o valor é greater than or equal to (maior ou igual a) outro valor.
.should('be.lte', valor): Verifica se o valor é less than or equal to (menor ou igual a) outro valor.

Asserções de Existência e Visibilidade
.should('exist'): Verifica se um elemento existe no DOM, mesmo que não esteja visível
.should('be.visible'): Verifica se um elemento está visível para o usuário (não oculto por CSS, como display: none ou visibility: hidden).
.should('not.be.visible'): Verifica se um elemento não está visível.
.should('be.hidden'): Similar a 'not.be.visible', mas mais explícito para elementos ocultos.
.should('not.exist'): Verifica se um elemento não existe no DOM.


Asserções de Texto e Conteúdo

.should('contain', texto): Verifica se um elemento contém um determinado texto (parcial ou completo).
.should('have.text', texto): Verifica se o texto completo de um elemento é exatamente igual a outro.
.should('match', regex): Verifica se o texto de um elemento corresponde a uma expressão regular.


Asserções de Atributos e Classes CSS
should('have.attr', nomeDoAtributo, valor): Verifica se um elemento possui um determinado atributo com um valor específico.
.should('have.class', nomeDaClasse): Verifica se um elemento possui uma classe CSS específica.
.should('have.css', propriedadeCSS, valorCSS): Verifica se um elemento tem um estilo CSS específico aplicado.
.should('be.enabled'): Verifica se um elemento de formulário (como um botão ou campo de input) está habilitado.
.should('be.disabled'): Verifica se um elemento de formulário está desabilitado.

.should('be.selected'): Verifica se uma opção em um select está selecionada.

.should('be.checked'): Verifica se um checkbox ou radio button está marcado.

.should('not.be.checked'): Verifica se um checkbox ou radio button não está marcado.

Asserções Negativas
.should('not.exist')

.should('not.have.class', 'inativo')

.should('not.contain', 'Erro')