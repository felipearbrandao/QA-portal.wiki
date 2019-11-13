Todo o código desenvolvido no projeto deve seguir o padrão de javascript do AirBnB, que pode ser encontrado em:

https://github.com/airbnb/javascript

De modo a garantir que os padrões de estilo estejam sendo seguidos, recomenda-se o uso de um linter. Especificamente, recomendamos o [ESLint](https://eslint.org/). 

O linter já deve estar instalado pois deve estar presente como dependência do projeto, todavia ele pode ser instalado (junto com as configurações do AirBnB e plugins para o React Native) com:

* npm install --save-dev eslint babel-eslint eslint-config-airbnb eslint-plugin-jsx-a11y eslint-plugin-react eslint-plugin-import

O ESLint pode ser configurado [manualmente](https://eslint.org/docs/user-guide/configuring), mas recomenda-se usar apenas as configurações do AirBnB.

Com isso, para checar se há algo fora do padrão basta usar o comando:

npm run lint