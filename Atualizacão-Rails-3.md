# Nova tentativa (branch rails-3-0-7)
## Plugins removidos
### Necessita de upgrade
- vote_fu
- validation_group

### Aparentemente desnecessários
- translate_routes
- rails_xss
- searchlogic

## Plugins removidos e instalados como Gems
- authlogic
- pagseguro

## Gems atualizados
- WillPaginate: provavelmente será necessário mudar a implementação do ``EndlessRenderer``
- mysql2

# Old
### Vantagens:

Javascript nao-obstrusivo, plugins e gems mais atualizados, 


### TODO:

mudar chamadas para helpers rails ajax do tipo page.insert_html pelo codigo jquery correspondente e assim eliminar a necessidade da biblioteca jrails (desejável)

ver a questao session & cookies & uploadify

checar chamadas (forms, link_to) ajax, aparentemente estao funcionando.

Atualizar activemail e descomentar linha 21 de user.rb 
Atualizar activerecord 
Atualizar Routes

### Bugs:

descomentar ActionDispatch::Routing::Translator.translate_from_file('lang','i18n-routes.yml')  em routes.rb dá pau de arquivo nao encontrado. Aparentemente ele nao é carregado na inicializacao = rotas nao traduzidas.

faketabs não está renderizando corretamente

problema render 2 vezes (yeld aninhado): @content_for_layout foi removido em Rails 3. Temos que usar a lógica do yeld (:alguma_coisa)

acts_as_state_machine precisa ser atualizado (idea: usar pluginaweek-state_machine) métodos que usam a maquina de estados estao bugando.

verificar problemas com rspec:

* Template Missing: verificar o caminho completo (tipo "environments/new/new" ao inves de "new/new")
* Métodos que enviam email estao bugando (falta atualizar activemail)

### Referências:

* Ppt : [[http://wenku.baidu.com/view/377148946bec0975f465e230.html]] 
* Release notes : [[http://edgeguides.rubyonrails.org/3_0_release_notes.html]]
* Railscasts : [[http://railscasts.com/episodes/225-upgrading-to-rails-3-part-1]]

comando para verificar: **sudo rake rails:upgrade:check**

só lembrando nova sintaxe para inicia o server: **sudo rails s**

## LOG DE ALTERACOES (branch Rails 3)


### Gems:

* basicamente baixei para as versoes mais recentes q ja suportam rails 3
* desert (nao suportado, mas nao usado) = removido
* "factory_girl_rails" é a versao do factory_girls para rails 3
* will_pagina (atualizado para versao p Rails 3)
* OBS: Mudei o protocolo de git:// para https:// por conta do firewall aqui da faculdade.
* adicionado: gem 'dynamic_form' pq error_messages_for foi removido em rails 3


### Plugins:

* jrails (removido) -> gem 'jquery-rails', '>= 0.2.6' (adapter jquery oficial p Rails 3)
* calendar_helper (removido - nao utilizado?)
* pagseguro (trocado por gem atual)
* authlogic oauth (trocado por branch rails 3)
* search_logic  (suprimido, descontinuado p Rails 3)
* rails_xss (nao mais necessario em Rails 3)
* validationgroup (ActiveRecord::Errors -> ActiveModel::Errors)
* vote_fu (substituido por branch rails 3)
* translate_routes (substituido por gem atual)
* simple_private_messages (atualizado p Rails 3)
* rails-ckeditor (substituido por gem p Rails 3)
* ajaxfull-rating  (substituido por gem p Rails 3)
* acts_as_state_machine (descontinuado, foi necessario migrar para o pluginaweek-state_machine)

### Código (ao menos 80% das modificacoes):

adicionado rails.js do gem rails_ujs (adapter oficial para jQuery) para fazer o bind das funcoes ajax de rails com jquery + unobstrusive.  <%= csrf_meta_tag %> no header para csrf protection.

adicionado set_table_name "quotas" em quota.rb pois por algum motivo rails buscava pela tabela "quota" no singular.

remocao <%= h -> <%= 

coisas do tipo render :action => "new/new" -> render :action => "environments/new/new"  (senao "missing template" em rails 3)

include Authlogic::TestCase em spec_helper.rb

session_store: comentado metodo q adicionava um usado no 

@content_for_layout -> yield

removido plugin authlogic_oauth, adicionado a gem authlogic

safe_helper : retirado ActionController::Routing -> ActionDispatch::Routing

remocao de /lib/rspec.rake  (rspec2 mantem o arquivo da task na propria gem) 

pasta /lang movida para o padrao rails 3: /config/locales

adicionado Redu::Application.configure do ... end em cada arquivo de /environment/ e o contéudo "configure.XXX" sendo colocado no corpo (desta forma o metodo "configure" ficara acessivel)

adicionado /script/rails.rb e removendo tasks do formato antigo (generate, server, destroy, etc).

adicionando config.ru na raiz

removidos /config/preinitializer.rb 

response.should... have_tag -> have_selector

session_store / secret

validate_on_update -> validate .. :on => :update

named_scope -> scope

WillPaginate::LinkRenderer -> WillPaginate::ViewHelpers::LinkRenderer
criei um initializer pro will_paginate em /initializers/will_paginate.rb

coisas do tipo <% form_tag .. foram substituidas por <%= form_tag pelo script "update_forms_rails3"

ActionController::Base.consider_all_requests_local -> Rails.application.config.consider_all_requests_local

Essa foi tricky: "Rails 3 doesn’t autoload files under the lib directory anymore (aka lazy loading)." é necessario adicionar: require 'authenticated_system' require 'localized_application' em base_controller.rb para que o include AuthenticatedSystem tivesse efeito. Da mesma forma, require 'viewable' em lectures_controller; require 'community_engine_sha1_crypto_method' em user.rb

form_remote_for e remote_form_for -> form_for .. :remote => true
bem como: link_to_remote -> link_to ... :remote => true

modificacoes em development.rb , test.rb e production:

  # Print deprecation notices to the Rails logger
  config.active_support.deprecation = :log ou :stderr

  # Enable locale fallbacks for I18n (makes lookups for any locale fall back to
  # the I18n.default_locale when a translation can not be found)
  config.i18n.fallbacks = true

  replicacao de VIDEO_TRANSCODED, VIDEO_ORIGINAL, de acordo com o ambiente (pois estava dando exception de redefinicao de constante, ex em application.rb e development.rb) 

  removido: config.action_view.cache_template_loading



