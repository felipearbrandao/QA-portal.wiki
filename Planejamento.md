## Plano de desenvolvimento

O projeto possui um Roadmap [(exemplo VS Code)](https://github.com/microsoft/vscode/wiki/Roadmap)
revisado semestralmente e acordado com os stakeholders que descreve em alto nível tópicos e temas importantes a serem trabalhados nos próximos 6 meses.

Os itens do Roadmap são trabalhados em iterações mensais, desenvolvendo marcos
do projeto. O planejamento do trabalho durante uma iteração é descrito
em um plano de iteração [(exemplo VS Code)](https://github.com/microsoft/vscode/issues/83930). 
Uma iteração é dividida em segmentos de uma semana de modo que: 

* a primeira semana é focada em monitorar resultados da release anterior
e planejar a próxima iteração.

* as semanas dois e três são focadas em desenvolvimento normal de acordo
com o plano.

* a última semana é focada no processo de release da iteração, verificando se
tudo está de acordo.

Desse modo a idéia é que, ao final de uma iteração, o conteúdo do plano
de iteração resulte em uma melhoria incremental e entregável no produto.

Além disso, ao final de uma iteração deve ser desenvolvido um artefato
descrevendo como o processo de release ocorreu e o que aconteceu
durante o processo. Para isso, pode ser usada a checklist de verificação
da última semana ([exemplo VS Code](https://github.com/microsoft/vscode/issues/83503), [exemplo checklist](https://github.com/Microsoft/vscode/wiki/Running-the-Endgame)).

## Release

O foco da última semana consiste no processo de release, o que inclui verificar se o trabalho realizado está dentro dos padrões de qualidade propostos para o projeto.

Para isso uma checklist deve ser desenvolvida detalhando os procedimentos adotados na checagem [(exemplo VS Code)](https://github.com/Microsoft/vscode/wiki/Running-the-Endgame). Essa checklist deve funcionar também como plano de garantia de qualidade, descrevendo como o plano de testes será implantado na verificação, listando revisões que serão realizadas e quem é responsável por realizá-las e o que deve ser verificado e validado no projeto para que as metas de qualidade sejam cumpridas.

## Monitoramento

Idealmente, uma release deve resultar em uma melhoria incremental no projeto que avança os objetivos traçados no Roadmap. Falhas e defeitos resultantes da nova release devem ser reportados e sua existência levada em conta no planejamento da próxima iteração. Além disso, deve-se coletar métricas relevantes para o monitoramento da qualidade do projeto.