## Linguagem

O projeto é desenvolvido no framework React Native, tendo como alvo a plataforma Android. Mais informações sobre o que é necessário para rodar o projeto podem ser encontradas na página de [Setup de Ambiente](https://github.com/ShakaWaka/QA-portal/wiki/Setup-do-Ambiente).

## Padrão de código

Todo o código desenvolvido no projeto deve seguir o padrão de javascript do AirBnB, que pode ser encontrado em:

* https://github.com/airbnb/javascript

Uma vantagem do uso dos padrões do AirBnB para projetos em React Native é que ele também dá padrões de
React e CSS dentro de Javascript, que são essenciais para React Native. Esses padrões podem ser encontrados abaixo:

* https://github.com/airbnb/javascript/tree/master/react
* https://github.com/airbnb/javascript/tree/master/css-in-javascript

## Linter

De modo a garantir que os padrões de estilo estejam sendo seguidos, recomenda-se o uso de um linter. Especificamente, recomendamos o [ESLint](https://eslint.org/). 

O linter já deve estar instalado pois deve estar presente como dependência do projeto, todavia ele pode ser instalado (junto com as configurações do AirBnB e plugins para o React Native) com:

* npm install --save-dev eslint babel-eslint eslint-config-airbnb eslint-plugin-jsx-a11y eslint-plugin-react eslint-plugin-import

O ESLint pode ser configurado [manualmente](https://eslint.org/docs/user-guide/configuring), mas recomenda-se usar apenas as configurações do AirBnB.

Com isso, para checar se há algo fora do padrão basta usar o comando:

* npm run lint

## Ferramentas de Testes

É requerido o desenvolvimento de testes para garantir o controle da qualidade no projeto. Verifique a página sobre [testes](https://github.com/ShakaWaka/QA-portal/wiki/Testes) para entender melhor os tipos de testes a serem realizados.

As ferramentas para suporte aos testes são apresentadas na seção de [ferramentas de teste](https://github.com/ShakaWaka/QA-portal/wiki/Ferramentas-de-Teste) da wiki