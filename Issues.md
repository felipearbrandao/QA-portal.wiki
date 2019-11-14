# Issues

Issues (bugs e requisições de features) são reportadas e acompanhadas pela
ferramenta disponibilizada pelo próprio Github, que pode ser encontrada
na aba Issues.

Não é objetivo das Issues servir de fórum para perguntas ou dúvidas. Para isso
busque os canais de comunicação apropriados.

# Submetendo uma Issue

## Antes de submeter uma Issue

* Se a sua Issue for uma pergunta ou dúvida, busque os canais de comunicação
apropriados ao invés de submeter a Issue.

* Use a ferramenta de busca no Github para verificar se alguém já submeteu
algo parecido.

* Caso alguém já tenha submetido a Issue, faça comentários relevantes e adicione
a sua opinião, mas não readicione a Issue como um comentário e/ou nova Issue.

* Verifique os padrões e templates para submeter Issues.

# Triagem de Issues

O processo de triagem de Issues submetidas pela comunidade
é feito por um membro do time, rotacionado semanalmente.
A triagem de Issues submetidas por um membro do time deve ser
feita pelo próprio membro que submeteu a Issue.

No processo de triagem as Issues devem ser marcadas com labels de acordo
com as regras descritas nesses documentos.

Uma Issue, durante a triagem, pode estar em um de três estados, marcados
com as respectivas labels: Closed, Review e Accepted.

* Fechando Issues

Issues podem ser fechadas por qualquer um desses motivos:

|Descrição   |Label   |
|---|---|
|A Issue é obsoleta e/ou já foi consertada.|	*obsolete|
|Caso Issue seja marcada com needs-more-info, mas não foi obtido retorno.|	*missing-info|
|Issue já existe.|	*duplicate|
|Comportamento descrito pela Issue está de acordo com o Design.|	*as-designed|
|Issue é uma pergunta, redirecionar para Comunicações.|	*question|
|Off-topic, não contém informação útil ou foi um erro.|	*invalid|
|Não foi possível reproduzir a Issue com as informações passadas.|	*not-reproducible|
|A requisição de feature foi considerada fora de escopo.|	*out-of-scope|

* Aceitando Issues

|Descrição   |Label   |
|---|---|
|Falta informação. Dar tempo para retorno, se não retornar marcar como missing-info e fechar |needs-more-info   |
|É um bug   |bug   |
|É uma feature   |feature-request   |
|Não decidido se bug ou feature|under-discussion|
|Relacionado aos processos|process|
|Relacionado à implementação/arquitetura/tecnologia|engineering|

## Important Issues

Issues devem ser marcadas com a label important se:

* Causarem perdas de dados
* Quebrarem features essenciais
* Problemas críticos de segurança e performance
* Problemas de UI que tornam algo inutilizável

## Template

O template de issue ajuda na padronização da criação de issues. Um bom template pode ser visto a seguir na [página de templates](https://github.com/ShakaWaka/QA-portal/wiki/Templates)