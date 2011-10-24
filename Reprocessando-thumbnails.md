Ao adicionar um novo estilo aos thumbnails é necessário reprocessar os mesmos para que o novo estilo seja aplicado. Tal tarefa 
é feita pelo método ``reprocess`` do paperclip. 

Para reprocessar os thumbnails de User e Environment, por exemplo, o código abaixo pode ser utilizado.

```ruby
[User, Environment].each do |klass|
  klass.where("avatar_file_name IS NOT ?", nil).each do |entity|
    entity.avatar.reprocess!
  end
end
```
