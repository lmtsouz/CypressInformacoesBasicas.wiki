Para iniciar um projeto no cypress é preciso ter instalado o VS Code - https://code.visualstudio.com/  ter instalado o node js - https://nodejs.org/pt

Após vamos executar alguns comandos no terminal para baixar o cypress no projeto a ser automatizado:

1. npm init -y  //Isso criará um arquivo package.json básico para gerenciar as dependências do seu projeto.

2. npm install cypress --save-dev  // instalar o Cypress como uma dependência de desenvolvimento.

3. npx cypress open  //abrir a interface gráfica do Cypress

Ao executar npx cypress open pela primeira vez, o Cypress criará uma estrutura de pastas padrão para os seus testes (como cypress/e2e, cypress/fixtures, cypress/support) e também oferecerá um guia para configurar seu primeiro teste.


