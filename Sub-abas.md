## O que são sub-abas
Abas que estão dentro de outras abas ou filtros que são utilizados como subabas.
Exemplo:
![SubAbas](file:///home/tiagolima/Desktop/subabas.png)
## Helper
O helper ``real_tabs`` recebe como parâmetro o id da ``div`` que é desejado tornar aba e o título que será representado.
``` erb
<%= real_tabs ["tabs-1", "Biografia"],["tabs-2", "Currículo"], ["tabs-3", "Outra aba"] do %>
```

É preciso colocar no block do ``real_tabs`` as divs correspondentes das abas com os id's já declarados. Por exemplo: 

``` html
<div class="clearfix" id="tabs-1">Olá</div> 
<div class="clearfix" id="tabs-2"> <p>Hello moto!</p> </div>
<div class="clearfix" id="tabs-3"> <p>Outra aba 3!</p> </div> 
```

Reforçando, é preciso colocar todas as div's que serão abas dentro do bloco do ``real_tabs``.