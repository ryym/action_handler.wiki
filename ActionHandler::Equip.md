Though a handler can be a plain Ruby class, you often need some basic controller functionalities.
`ActionHandler::Equip` provides them.

## Custom arguments definition

You can define custom injectable arguments by `arg` and `args`.
See [Arguments Injection](https://github.com/ryym/action_handler/wiki/Arguments-Injection) page for details.

## Instance methods

`ActionHandler::Equip` adds three instance methods to a handler: `render`, `urls`, and `redirect_to`.

### `render`

It allows you to use `render` in a handler.
This `render` does nothing but just returns a given hash. It makes code a bit more readable.

```ruby
def show(id)
  user = User.find(id)
  render json: { user: user }
  # { json: { user: user } }
end
```

### `urls`

This is an alias of `Rails.application.routes.url_helpers`.
Unlike controllers, handlers does not include url helpers.

```ruby
def show(id)
  user = User.find(id)
  render json: {
    user: user,
    profile_url: urls.profile_path(user),
  }
end
```

### `redirect_to`

This method allows you to represent a redirection.
It returns `ActionHandler::Call` instead of a hash,
but this is just a value so you can test it as well.

```ruby
def create(user_params)
  user = User.new(user_params)
  if user.save
    redirect_to urls.users_path, notice: 'Welcome!'
  else
    render action: :new, locals: { user: user }
  end
end
```

Test case:

```ruby
it 'redirects after user created' do
  handler = UsersHandler.new
  res = handler.create(valid_user_params)
  expected_res = ActionHandler::Call.new(:redirect_to, [urls.users_path, { notice: 'Welcome!' }])
  expect(res).to eq(expected_res)
end
```

Other controller methods for response like `send_data` and `send_file` will be supported later.

## Other utilities

### `as_controller`

You can use this to configure a controller inside of a handler.

```ruby
class FooHandler
  include ActionHandler::Equip

  # This block is evaluated in the controller context.
  as_controller do
    p self
    #=> FooController

    before_action do
      Rails.logger.info("parameters: #{params}")
    end
  end

  def index(params)
    # ...
  end
end

class FooController < ApplicationController
  use_handler { FooHandler.new }
end
```

### `action_methods`

You can use this to specify action methods explicitly.

```ruby
class FooHandler
  include ActionHandler::Equip

  action_methods :a, :c

  def a
    # ...
  end

  def b
    # not used
  end

  def c
    # ...
  end
end
```

By default, all public methods except super class methods are registered as controller methods.
If `action_methods` is specified, only the specified methods are registered.

