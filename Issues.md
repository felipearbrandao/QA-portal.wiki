# Issues

Issues (bugs e requisições de features) são reportadas e acompanhadas pela
ferramenta disponibilizada pelo próprio Github, que pode ser encontrada
na aba Issues.

Não é objetivo das Issues servir de fórum para perguntas ou dúvidas. Para isso
busque os canais de comunicação apropriados.

# Submetendo uma Issue

## Antes de submeter uma Issue

* Se a sua Issue for uma pergunta ou duvida, busque os canais de comunicao
apropriados ao inves de subemeter a Issue

* Use a ferramenta de busca no Github para verificar se alguem ja submeteu
algo parecido

* Caso alguem ja tenha submetido a Issue, faca comentarios relevantes e adicione
a sua opiniao, mas nao readicione a Issue como um comentario e/ou nova Issue.

* Verifique os padroes para submeter Issues

* TODO Padrao de issue

* TODO Issue fora de escopo, escrever que quem submeteu tem que melhorar request tipo:
We therefore close feature requests we cannot address with out-of-scope while we assign feature requests we don't plan to address but want to give you time to weigh in to the Backlog Candidates milestone.
If you feel your feature request deserves to stay open, improve your use case and ping us or gather more up-votes.

# Triagem de Issues

O processo de triagem de Issues submetidas pela comunidade
é feito por um membro do time, rotacionado semanalmente.
A triagem de Issues submetidas por um membro do time devem ser
feita pelo proprio membro que submeteu a Issue.

No processo de triagem as Issues devem ser marcadas com labels de acordo
com as regras descritas nesses documentos.

Uma Issue, durante a triagem, pode estar em um de três estados, marcados
com as respectivas labels: Closed, Review e Accepted.

* Fechando Issues

Issues podem ser fechadas por qualquer um desses motivos:

|desc   |label   |
|---|---|
|A Issue eh obsoleta e/ou ja foi consertada.|	*obsolete|
|Caso Issue seja marcada com needs-more-info, mas nao foi obtido retorno.|	*missing-info|
|Issue ja existe.|	*duplicate|
|Comportamento descrito pela Issue esta de acordo com o Design.|	*as-designed|
|Issue eh uma pergunta, redirecionar para Comunicacoes.|	*question|
|Off-topic, nao contem informacao util ou foi um erro.|	*invalid|
|Nao foi possivel reproduzir a Issue com as informacoes passadas.|	*not-reproducible|
|A requisicao de feature foi considerada fora de escopo.|	*out-of-scope|

* Aceitando Issues

|desc   |label   |
|---|---|
|not possible to assign a type label due to missing information |needs-more-info   |
|bug   |bug   |
|feature   |feature-request   |
|n decidido se bug ou feature|under-discussion|
|relacionado aos processos|proceess|
|relacionado a implementacao/arquitetura/tecnologia|engineering|

## Important Issues

Issues devem ser marcadas com a label important se:

* Causarem perdas de dados
* Quebrarem features essenciais
* Problemas criticos de seguranca e performance
* Problemas de UI que tornam algo inutilizavel

## Template

O template de issue ajuda na padronização da criação de issues. Um bom template pode ser visto a seguir na [página de templates](https://github.com/ShakaWaka/QA-portal/wiki/Templates)