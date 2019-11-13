# Ferramentas de teste

## Ferramentas disponíveis

Existem diversas ferramentas disponíveis atualmente que atendem as necessidades para dar suporte aos testes desenvolvidos. Algumas delas são:

* [Jest](https://jestjs.io/)
* [Mocha](https://mochajs.org/)
* [Jasmine](https://jasmine.github.io/index.html)
* [Nightwatch](https://nightwatchjs.org/)
* [Protactor](https://www.protractortest.org/#/)

Cada uma dessas ferramentas possuem pró e contras, e podem ser utilizados de acordo a necessidade do projeto. No nosso projeto, será descrito o uso das ferramentas [Jest](https://jestjs.io/) e [Mocha](https://mochajs.org/).

***
## Documentação de uso Jest

Jest é um framework de teste para a linguagem JavaScript que tem como foco simplicidade. Funciona em projetos que utilizem: Babel, TypeScript, Node, React, Angular, Vue entre outros. 

Algumas das razões de escolha para utilização do Jest:

* Cobertura de código - Não necessita de configuração adicional para gerar relatório de cobertura.
* Rápido e seguro - Testes podem ser rodados em paralelo e possuem um único estado global.
* Mocking fácil - Simplifica o processo de mocking de objetos importados.
* Exceções bem descritivas - torna fácil verificar o motivo de falha do teste.

A **documentação completa** do Jest pode ser encontrado no seguinte link: https://jestjs.io/docs/en/getting-started

### Instalação

Para instalar o Jest, é necessário um dos dois gerenciados de pacotes mais populares da linguages JavaScript, `npm` ou `yarn`. Feita a instalação de um desses gerenciadores, basta rodar um dos comandos na pasta do projeto:

`yarn add --dev jest` Ou `npm install --save-dev jest`

### Utilização

A sintaxe básica de um teste utilizando Jest é a seguinte:

> test(`nome do teste`, () => {  
  `código de teste`  
});  

É importante ressaltar que o nome do teste deve conter uma afirmação imperativa, contendo o que exatamente se deseja obter com aquele teste. Um exemplo básico de teste pode ser visto na imagem a seguir, onde a função da direita representa a função a ser testada e o da esquerda a função de teste em si.

[[https://github.com/ShakaWaka/QA-portal/blob/master/jest_test.png]]

Para rodar os testes desenvolvidos basta adicionar o seguinte script ao arquivo `package.json`:

>"scripts": {  
    "test": "jest"  
}

e executar o seguinte comando no terminal:

`yarn test` ou `npm run test``

Os testes são feitos utilizando os chamados `Matchers`. Existem diversos tipos de Matchers no Jest, a lista completa pode ser encontrado em: https://jestjs.io/docs/en/expect. Em seguida, serão dados alguns exemplos de uso dos Matchers:

* **Números**

> const value = 2 + 2;  
expect(value).toBeGreaterThan(3);  
expect(value).toBeGreaterThanOrEqual(3.5);  
expect(value).toBeLessThan(5);  
expect(value).toBeLessThanOrEqual(4.5);  

* **Strings** - Geralmente testadas utilizando [expressões regulares](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions)

> expect('Christoph').toMatch(/stop/);

* **Veracidade**

> const z = 0;  
expect(z).not.toBeNull();  
expect(z).toBeDefined();  
expect(z).not.toBeUndefined();  
expect(z).not.toBeTruthy();  
expect(z).toBeFalsy();  

Caso seja necessária a utilização de [Mocks](https://devopedia.org/mock-testing) o Jest oferece uma vasta gama de opções, tanto para implementações, funções, retorno de valores. A documentação referente a Mocks pode ser encontrada em: https://jestjs.io/docs/en/mock-functions.

***
## Documentação de uso Mocha

Mocha é um framework de testes para JavaScript com diversas funcionalidades que pode rodar com Node.js ou no navegador, tornando testes assíncronos simples. Os testes rodam sequencialmente, permitindo relatórios flexíveis e acurados enquanto mapeia exceções para os devidos casos de teste.

A **documentação completa** do Mocha pode ser encontrado no seguinte link: https://mochajs.org/api/mocha.js.html

### Instalação

Para instalar o Mocha, é necessário um dos dois gerenciados de pacotes mais populares da linguages JavaScript, `npm` ou `yarn`. Feita a instalação de um desses gerenciadores, basta rodar um dos comandos na pasta do projeto:

`yarn add --dev mocha` Ou `npm install --save-dev mocha`

### Utilização

A sintaxe padrão de um teste utilizando Mocha é a seguinte:

> it(`nome do teste`, () => {  
  `código de teste`  
}); 

É importante ressaltar que o nome do teste deve conter uma afirmação imperativa, contendo o que exatamente se deseja obter com aquele teste. Um exemplo básico de teste pode ser visto na imagem a seguir:

[[https://github.com/ShakaWaka/QA-portal/blob/master/mocha_test.png]]

Para rodar os testes desenvolvidos basta adicionar o seguinte script ao arquivo `package.json`:

>"scripts": {  
    "test": "mocha"  
}

e executar o seguinte comando no terminal:

`yarn test` ou `npm run test``

Assim como no Jest, os testes utilizam-se de assertivas. Porém, no Mocha, não existe uma biblioteca padrão, ou seja, várias podem ser utilizadas de acordo com a preferências. Algumas das mais populares são:

* [should.js](https://github.com/shouldjs/should.js)
* [expect.js](https://github.com/Automattic/expect.js)
* [chai](https://www.chaijs.com/)
* [better-assert](https://github.com/tj/better-assert)
* [unexpected](https://unexpected.js.org/)

Para o uso do [chai](https://www.chaijs.com/), existem vários tipos de estilos de assertivas que podem ser utilizados, de acordo com a necessidade. Uma documentação detalhada desses estilos pode ser encontrada no seguinte link: https://www.chaijs.com/guide/styles/#assert
