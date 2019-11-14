## Planejamento

O trabalho é planejado através planos de iterações mensais, que definem marcos a serem cumpridos no projeto. Esses planos de iterações são desenvolvidos com base no Roadmap do projeto, que é um documento acordado com os stakeholders que define em alto nível objetivos a serem atingidos no semestre. Mais detalhes podem ser encontrados na página de [Planejamento](https://github.com/ShakaWaka/QA-portal/wiki/Planejamento) da wiki.

## Iteração

Em um plano de iteração são alocados recursos e pessoal para que os marcos dispostos sejam cumpridos. Desse modo, elementos podem ser dados menos ou mais prioridade de acordo com sua importância.

O trabalho em uma iteração é dividido em quatro segmentos semanais:

* Semana 1: monitorar resultados da release anterior, tratar problemas que possam ter passado despercebidos e no final planejar a próxima iteração de acordo com o que aconteceu.

* Semana 2 e 3: trabalho normal de acordo com o plano de iteração

* Semana 4: verificar se trabalho realizado está de acordo com padrões de qualidade, verificar testes de aceitação de acordo com plano de testes e no final publicar a release internamente.

## Trabalho semanal

Consiste em executar itens de trabalho conforme dispostos no plano de iteração. Idealmente, todos os itens de trabalho devem ser finalizados até o final da semana 3, contudo dependendo de fatores que possam ser encontrados, esses itens podem ser adiados para o próximo marco ou voltarem para análise.

Todo código desenvolvido deve estar devidamente documentado. Essa documentação será adicionada à documentação principal no processo de release, se tudo ocorrer bem.

* **Metodologia dos testes**

Para desenvolvimento dos testes, será utilizada a metodologia de `Desenvolvimento Orientado a Testes`, com ciclo demonstrado no diagrama a seguir: 

[[https://github.com/ShakaWaka/QA-portal/blob/master/TDD_1.jpg]]

* **Padrão de codificação**

O código desenvolvido deve estar de acordo com os padrões de Javascript do AirBnB, conforme página descrito na [padrões](https://github.com/ShakaWaka/QA-portal/wiki/Padr%C3%A3o-de-codifica%C3%A7%C3%A3o). Esses padrões podem ser verificados em:

> https://github.com/airbnb/javascript

> https://github.com/airbnb/javascript/tree/master/react

> https://github.com/airbnb/javascript/tree/master/css-in-javascript

* **Canais de comunicação**

Use os [canais de comunicação](https://github.com/ShakaWaka/QA-portal/wiki/Comunica%C3%A7%C3%A3o) para discutir o desenvolvimento do projeto e se manter a par do que acontece na iteração atual.

## Publicação da release

Antes de publicar a release é preciso checar se tudo está de acordo. Para isso,
deve ser usada uma checklist [(exemplo VS Code)](https://github.com/Microsoft/vscode/wiki/Running-the-Endgame) que defina os procedimentos a serem adotados na checagem.

Conforme a checklist, os testes (ver página de [Testes](https://github.com/ShakaWaka/QA-portal/wiki/Testes)) devem ser executados de acordo com o plano de testes.