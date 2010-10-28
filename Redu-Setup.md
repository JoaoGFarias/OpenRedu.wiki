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
4. Bundler Gem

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
Basta executar a linha abaixo:
```bash
$ sudo apt-get install libmagick9-dev ruby1.8-dev
```

###Instalando Bundler Gem
Este Gem é usado, pois através deste dele todos os Gems utilizados no Redu são instalados automaticamente.
```bash
$ sudo gem install bundler
```

