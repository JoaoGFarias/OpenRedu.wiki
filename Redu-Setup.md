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
Pegar a última versão em: [[Rubyforge RubyGems|http://rubyforge.org/frs/?group_id=126]].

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
$ sudo apt-get install libmagick9-dev ruby1.8-dev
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

##Mac OS
##Windows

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

##Criando as tabelas
Executar a *rake task migrate* para que todas as tabelas sejam criadas.
```bash
$ rake db:migrate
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