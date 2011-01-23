A melhor forma de logar o usuário é incluir o módulo de teste do authlogic e criar uma instância do UserSesion. Como descrito abaixo:

```ruby
activate_authlogic
UserSession.create @plan.user
```

Isso pode ser feito num before, por exemplo:


```ruby
require 'spec_helper'
require 'authlogic/test_case'

describe PlansController do
  context "for Course" do
    before do
      @plan = Factory(:plan)
    end

    context "when GET confirm" do
      before do
        activate_authlogic
        UserSession.create @plan.user
        get :confirm, :id => @plan.id, :locale => "pt-BR"
      end

      it "should load a plan"
      it "should generate an order"
  
  end
end
```