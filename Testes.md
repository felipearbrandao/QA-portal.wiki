# Tipos de teste

## Fases de teste

Os testes utilizados no sistema foram divididos em cinco fases:

* **Testes unitários**
* **Testes de integração**
* **Teste de fumaça**
* **Teste de sistema**
* **Teste de aceitação**

As fases podem ser melhor visualizadas no diagrama a seguir:

[[https://github.com/ShakaWaka/QA-portal/blob/master/phases_test.png]]

As fases devem ser realizadas na ordem que foram exemplificadas no diagrama(primeiro realizar testes unitários e por último testes de aceitação). A ordem foi definida visando a melhor utilização de cada tipo de testes e a maior garantia de qualidade.

***
### Teste unitário

Processo de testar individualmente um componente ou módulo de software. É geralmente feito pelo programador e não pelos testadores, visto que requer conhecimento detalhado do design interno do programa e de código. Para isolar os problemas que podem aparecer, cada caso de teste deve ser testado independentemente.

A unidade é a menor parte que pode ser testado do software. O teste possui geralmente poucas entradas e somente uma saída.

Para mais informações sobre testes unitários, verificar http://softwaretestingfundamentals.com/unit-testing/.

***
### Teste de integração

É o processo de teste de software no qual módulos ou componentes individuais do sistema são combinados e testados como um grupo. Esse tipo de teste é conduzido para avaliar a conformidade do sistema com o que foi especificado nos requisitos funcionais do plano de desenvolvimento. Geralmente ocorre após realizados os testes unitários e antes dos testes de aceitação. Um teste de integração tem como entrada módulos ou componentes que passaram por testes unitários, agrupa os mesmos em módulos maiores, e entrega como saída um sistema integrado pronto para ser testado.

Para mais informações sobre testes de integração, verificar http://softwaretestingfundamentals.com/integration-testing/.

***
### Teste de fumaça

É o teste responsável por verificar que não existe nenhum tipo de defeito em alguma função critica ao funcionamento do sistema o que impossibilitaria que o time de teste testasse a aplicação em detalhes.

Caso seja verificado que alguma funcionalidade crítica esteja com problemas no estágio inicial de desenvolvimento, então a versão de produção pode ser rejeitada pelo time de teste e informar o ocorrido ao time desenvolvimento.

Esse tipo de teste deve ser realizado em cada etapa de build que não falhou, visto que ajuda a detectar defeitos em estágios iniciais.

O teste de fumaça é a ultima etapa antes que o build do software entre na fase de sistema.

Para mais informações sobre testes de fumaça, verificar http://softwaretestingfundamentals.com/smoke-testing/.

***
### Teste de sistema

Todo o sistema é testado de acordo com o que foi descrito nos requisitos. É um tipo de teste caixa-preta baseado nas especificações dos requisitos gerais e cobre toda as partes combinadas do sistema.

Dentro dos testes de sistema, especialmente os seguintes tipos de teste devem ser testados:

* **Teste de usabilidade** - Foca principalmente na facilidade do usuário de utilizar a aplicação, flexibilidade de gestão de controles e habilidade do sistema de atingir seus objetivos.

* **Teste de carga** - Necessário para verificar que o sistema funcionará com cargas de trabalho reais.

* **Teste de regressão** - Verifica que modificações feitas ao longo do processo de desenvolvimento não causaram novos bugs. Também garante que bugs antigos não voltem a aparecer com o tempo. 

Para mais informações sobre testes de sistema, verificar http://softwaretestingfundamentals.com/system-testing/.

***
### Teste de aceitação

É a ultima etapa no processo de teste, após o qual o software vai para produção. Verifica se o fluxo fim a fim do sistema está de acordo ou não com os requisitos de negócio e também se está de acordo com a necessidades do usuário final. O teste só é validado quando todas as funcionalidades estão funcionando como esperado.

Os testes de aceitação podem ser realizados de duas maneiras:

1.  Testes internos

* **Alpha teste** 

É realizado por membros da organização que desenvolveu o software mas não estão diretamente envolvidos no projeto(desenvolvimento ou testes). Geralmente membros do time de produto, vendas ou atendimento ao consumidor

2. Testes externos

* **Teste de consumidor**

Realizado pelos consumidores da organização que desenvolveu o software. Ocorre no caso em que o software não pertence à organização que o desenvolveu.

* **Beta teste (Teste de aceitação do usuários)**

Realizado pelos usuários finais do sistema. Podem ser consumidores ou consumidores dos consumidores.

Para mais informações sobre testes de aceitação, verificar http://softwaretestingfundamentals.com/acceptance-testing/.
