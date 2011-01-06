O Endless utilizado no Redu foi feito baseado no WillPaginate. O processo de utilização é o mesmo, porém ao invés de renderizar os links de paginação, o Endless é renderizado.

Para que isso ocorra, um novo Renderer para o WillPaginate foi definido no BaseController: o EndlessRenderer.

```ruby
# Renderer do WillPaginate responsável por renderizar
# a paginação no formato de Endless.
class EndlessRenderer < WillPaginate::LinkRenderer
  def to_html
    if @options[:class].eql? "pagination"
      @options[:class] = "endless"
    end

    unless @collection.next_page.nil?
      html = @template.link_to_remote "mais",
        :url => url_for(@collection.next_page), :method =>:get,
        :loading => "$('.#{@options[:class]}').html('" \
        + @template.escape_javascript(@template.image_tag('spinner.gif')) + "')"

      html = html.html_safe if html.respond_to? :html_safe
      @options[:container] ? @template.content_tag(:div, html, html_attributes) : html
    end
  end
end
```

O Renderer default do WillPaginate utilizado no Redu é o PaginationListLinkRenderer, como pode ser observado no config/environment.rb:

```ruby
WillPaginate::ViewHelpers.pagination_options[:renderer] = 'PaginationListLinkRenderer'
```

Portanto, quando for necessário utilizar o WillPaginate no formato de Endless, deve-se indicar o renderer alternativo a ser utilizado:

```ruby
will_paginate @events, :renderer => EndlessRenderer
```

Deve-se definir um rjs como resposta à requisição AJAX. Neste rjs, a listagem requisitada pelo usuário deve ser adicionada a listagem já existente na página visualizada e o Endless deve ser trocado para que o parametro `:page` seja trocado para o referente a próxima página.