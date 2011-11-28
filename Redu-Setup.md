Nesta página você encontrará todos os passos necessários para rodar o Redu em sua máquina.

**Roteiro**

1. Instalações do ambiente
      1. Ubuntu
      2. Mac OS
      3. Windows
2. Baixando o código do Redu
3. Rodando o Redu

Os requisitos necessários são:

1. Ruby 1.8.7
2. RubyGems
3. MySQL
4. RMagick
5. Bundler Gem
6. Git e SSH

#Instalações do ambiente
##Ubuntu

###Instalando Ruby 1.8.7

Pacotes pré-requeridos:
```bash
$ sudo apt-get install build-essential libssl-dev libreadline5-dev zlib1g-dev
```

Baixando source:
```bash
$ wget ftp://ftp.ruby-lang.org/pub/ruby/stable-snapshot.tar.gz
```

Talvez a versão estável seja a 1.8.8, melhor instalar a 1.8.7.
```bash
$ tar xzf stable-snapshot.tar.gz
```

Compilando e instalando:
```bash
$ cd ruby/
$ ./configure
$ make
$ sudo make install
```

Verificando instalação:
```bash
$ ruby -v
```

Deve mostrar algo do tipo:
```bash
ruby 1.8.7p5000 (2009-02-22) [i686-linux]
```

Verificando bibliotecas:
```bash
$ ruby -ropenssl -rzlib -rreadline -e "puts :Hello"
```

Deve mostrar:
```bash
Hello
```

###Instalando RubyGems
Pegar a última versão em: [[Rubyforge RubyGems|http://rubyforge.org/frs/?group_id=126]]. A última versão está com alguns problema de compatibilidade, aconselhável utilizar a versão 1.5.2 . Se tentar utilizar a última versão, atualizar aqui.

```bash
$ tar xzvf rubygems-x.x.x.tgz
$ cd rubygems-x.x.x
$ sudo ruby setup.rb
```

###Instalando MySQL
Basta instalá-lo através do apt-get:
```bash
$ sudo apt-get install mysql-server mysql-client
$ sudo apt-get install libmysql-ruby libmysqlclient-dev
```

###Instalando RMagick
Esta é uma interface entre Ruby e bibliotecas de processamento de imagem. Para instalar, basta executar a linha abaixo:
```bash
$ sudo apt-get install libmagickwand-dev imagemagick ruby1.8-dev
```

###Instalando Bundler Gem
Este Gem é usado, pois através deste dele todos os Gems utilizados no Redu são instalados automaticamente.
```bash
$ sudo gem install bundler
```

###Instalando o Git e SSH
Utilizamos o Git como sistema de controle de versão, portanto ele deve ser instalado. Além disso, é indicado instalar SSH para fazer a comunicação com o [[github.com]], local onde se encontra o código do Redu.
```bash
$ sudo apt-get install git-core git-svn ssh
```

### Outras referências
Existe também um "one command installer" para Unbutu, o [[RailsReady|http://thechangelog.com/post/2857400260/railsready-setup-script-to-get-ruby-and-rails-running?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed:+RubyInside+(Ruby+Inside)#content]]

##Mac OS
Instalar através do [[homebrew | https://github.com/mxcl/homebrew/]]:

* mysql
* imagemagick

```bash
brew update
brew install imagemagick
```

###Problemas com o Ghostscript no Mac
Se você estiver tendo erros de validação como abaixo em modelos que utilizam o Paperclip, uma possível solução é instalar o Ghostscript.

A instalação pode ser feita via [[homebrew|https://github.com/mxcl/homebrew/]]:
```bash
brew update
brew install ghostscript
```

Caso este procedimento falhe, é possível baixar o binário da versão 8.7 para o MacOSX [[aqui|http://ghostscript.googlecode.com/files/ghostscript-8.71-macosx.tar.gz]] e instalar da seguinte forma:

```bash
tar xzvf ghostscript-8.71-macosx.tar.gz]
cd ghostscript-8.71-macosx
sudo mv gs-8.71-macosx /usr/local/bin/gs
```

Para realizar este procedimento certifique-se que não há outra versão do Ghostscript instalada.






##Windows
Descrevendo rapidamente a instalação no windows.

### Ruby 1.87
Para o instalar o ruby na versão certa, é muito simples. Pelo site do RubyInstaller, http://rubyinstaller.org/downloads/, você pode pegar a versão desejada, no nosso caso a Ruby 1,87.
A instalação é muito simples, na base do next -> next.

### Kit de Desenvolvimento
No site, http://rubyinstaller.org/downloads/, baixe o Development Kit.

###Instalando RubyGems
Acho que já está incluso no Ruby 1.87, depois de instalar o ruby é sempre bom abrir o terminal de ruby e atualizar o gems.
```bash
gem update
```
###Instalando MySQL
No site do mysql você encontra um versão cliente para download. E' FORTEMENTE RECOMENDAVEL que voce instale uma versao Mysql community server 5.0.x e NAO a mais recente (5.1.x) . Versoes antigas podem ser encontradas em: http://olex.openlogic.com/packages/mysql/5.0.83

###Instalando RMagick
Vá nesse site http://rubyforge.org/projects/rmagick/ e baixe rmagick-win32 . Esse arquivo contem o ImageMagick e o RMagick compativel.

Atencao: voce deve instalar o ImageMagick e o gem RMagick A PARTIR DO zip que voce acabou de baixar acima, isso mantem a compatibilidade entre eles.

No arquivo zip, você tera que instalar o ImageMagick(next->next) e depois no README haverá a explicação.

O passo seguinte eh instalar a gem RMagick correspondente a versao do ImageMagick. Essa gem esta localizada no diretorio raiz do zip. Va no console, no path raiz onde voce extraiu o zip e digite: gem install rmagick --local . Isso devera instalar o gem.


###Instalando Bundler Gem
Este Gem é usado, pois através deste dele todos os Gems utilizados no Redu são instalados automaticamente. É a mesma coisa do Ubuntu.
```bash
$ sudo gem install bundler
```

Caso de algum problema relacionado ao Rmagick nesse passo, abra o arquivo Gemfile na raiz do projeto Redu e mude 'rmagick 2.12.2' para a versao que voce acabou de instalar acima (tipicamente '2.12.0') salve o arquivo e execute novamente o bundler (bundle install)

#Baixando o código do Redu

##Gerando um par de chaves ssh
Para acessar o cõdigo do Redu no github, é necessário gerar um par de chaves SSH e cadastrar a chave pública no github. Para gerar o par de chaves, basta executar o código abaixo:
```bash
$ ssh-keygen
```
Após isso, o par de chaves se encontrará em: `/home/seu_usuario/.ssh`. Você deve pegar a chave pública `id_rsa.pub` e cadastra-lá em **[[Account Settings > SSH Public Keys|https://github.com/account#ssh_bucket]]**.

##Finalmente baixando o código
Basta executar o comando *clone* do git:
```bash
$ git clone git@github.com:redu/redu.git
```

#Rodando o Redu
##Criar arquivo database.yml
Inicialmente você deve criar uma base de dados para o Redu. Em seguida, escrever o *database.yml*, segundo as configurações do seu Banco de Dados.

##Instalando Gems necessários ao Redu
Como foi dito anteriormente, esta tarefa é feita pelo Gem Bundler. Portanto, basta executar o seguinte comando:
```bash
$ bundle install
```
 Se você estiver usando o windows, e o RMagick não estiver funcionando. Faça o seguinte:

1. Copie o arquivo rmagick-2.12.0-x86-mswin32.gem (baixado de http://rubyforge.org/projects/rmagick/) para a pasta c:\Ruby187\lib\ruby\gems\1.8\cache\ e renomei-o para rmagick-2.12.0.gem (sem "-x86-mswin32")
2. Copie c:\Ruby187\lib\ruby\gems\1.8\gems\rmagick-2.12.0-x86-mswin32\ para c:\Ruby187\lib\ruby\gems\1.8\gems\rmagick-2.12.0\
3. Copie c:\Ruby187\lib\ruby\gems\1.8\specifications\rmagick-2.12.0-x86-mswin32.gemspec para c:\Ruby187\lib\ruby\gems\1.8\specifications\rmagick-12.0.gemspec
4. E edite o arquivo rmagick-2.12.0.gemspec e remova a linha "s.platform = %q{mswin32}"

Se o MYSQL nao estiver funcionando devido ao erro
“!!! The bundled mysql.rb driver has been removed from Rails 2.2. Please install the mysql gem and try again: gem install mysql."

siga essas instrucoes:
http://www.ninjacoding.net/archive/2010/01/11/the-bundled-mysql.rb-driver-has-been-removed-from-rails.aspx

##Criando as tabelas
Executar a *rake task schema load* para que todas as tabelas sejam criadas.
```bash
$ rake db:schema:load
```

Executar a *rake task migrate* para rodar alguma modificação ainda pendente.
```bash
$ rake db:migrate
```

##Inicializando os Submodules
O Redu ainda utiliza alguns plugins que estão como submodules do git (has_friends por exemplo), então precisamos executar dois comandos:
```bash
$ git submodule init
$ git submodule update
```

##Inserindo dados essenciais no BD
Executar a *rake task all* para que todos os dados necessários sejam inseridos no Banco de Dados.
```bash
$ rake bootstrap:all
```

##Iniciando o servidor
Finalmente, basta iniciar o servidor! (Não esquecer de iniciar o MySQL antes)
```bash
$ ruby script/server
```

#Redu is running, let's code! \o/