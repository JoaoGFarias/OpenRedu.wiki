Os testes end-to-end no OpenRedu são implementados usando o framework [Cucumber](https://cucumber.io/), com auxílio das gems [Capybara](https://github.com/jnicklas/capybara) e [Site Prism](https://github.com/natritmeyer/site_prism).

Para executar os testes, deve-se executar os seguintes comandos, a partir da pasta root do OpenRedu:

```
cd features
cucumber
```

As tags usadas no projeto são as seguintes:

* @scXX - Número do cenário na feature atual, inciando por 01.
* @sanity - Indicam os cenários que descrevem os [testes de sanidade](http://www.tutorialspoint.com/software_testing_dictionary/sanity_testing.htm)
* @automated - Indicam cenários que tem todos os passos automatizados
* @tobeautomated - Indicam cenários automatizáveis que ainda tem passos indefinidos
* @manual - Indicam cenários que tem passos manuais, implementados com a [função ask](http://technicaldebt.com/manual-cucumber-tests/)

Para rodar apenas os testes automatizados, excluindo os manuais, rode o comando:

```
cucumber --tags @automated --tags ~@manual
```

Mais informações sobre como rodar um sub-conjunto dos cenários usando tags podem ser encontradas na documentação do Cucumber: [Cucumber Tags](https://github.com/cucumber/cucumber/wiki/Tags)