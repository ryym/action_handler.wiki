[page_action_handler_equip]: https://github.com/ryym/action_handler/wiki/ActionHandler::Equip

Handler's action method can return three types of value:

- Hash object
- nil
- `ActionHandler::Call`

If you returns a hash, it will be passed to the controller's `render`.
So this will be a most basic return value of handler methods.

```ruby
def create(user_params)
   user = User.new(user_params)

   if user.save
     return { json: { ok: true, user: user } }
   end

   {
     status: :unprocessable_entity,
     json: { ok: false, errors: user.errors.full_messages },
   }
end
```

If you return a nil, Rails just renders a corresponding view.
Note that you cannot pass data to a view in this case. See the next section for details.

`ActionHandler::Call` is used to represent other type of responses such as redirection.
See [ActionHandler::Equip][page_action_handler_equip] page for details.

## Pass values to view

Unlike Rails controllers, you cannot use instance variables to pass values to a view.

```ruby
# This does NOT work in handlers.
# View cannot see `@user`.
def show(id)
  @user = User.find(id)
end
```

Instead, you always need to return a hash with `locals` object for that purpose.


```ruby
class UsersHandler
  def show(id)
    user = User.find(id)
    { locals: { user: user } }
  end
end
```

```erb
<%# views/users/show %>

<h1><%= user.name %></h1>

<%= render "user_detail", user: user %>
```

This restriction is intentional to enforce you to construct a handling process simply by input (arguments) and output (returned value). If you do so, you can test your action methods by providing some inputs and comparing its response with the expected value. So easy.

## Use `ActionHandler::Equip` utility

You can use some useful helpers like `render` and `redirect_to` by including `ActionHandler::Equip` in your handlers. See [ActionHandler::Equip][page_action_handler_equip] for details.
