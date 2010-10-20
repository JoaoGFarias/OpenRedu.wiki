#Organização do código

Como parte da política de gerenciamento de configuração do Redu é necessário seguir as seguintes recomendações durante o desenvolvimento.

##Trailing spaces

Antes de compartilhar qualquer código através do sistema de gerenciamento de versões é necessário remover todos espaços em branco ao fim das linhas. Tais espaços em branco geram uma série de problemas ao se realizar o diff entre dois arquivos, prejudicando o processo de merge. Para mais informações sobre este problema ver o artigo [1].

Muitos editores já possuem a funcionalidade de mostrar ou remover espaços em branco. Abaixo alguns exemplos:

###Vim

###GEdit

###TextMate

###Aptana

##Identação do código

Todo código deve ser corretamente identado.

#Referências

[1] http://stackoverflow.com/questions/1583406/why-does-git-care-about-trailing-whitespace-in-my-files