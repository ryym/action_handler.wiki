In handlers, you cannot access basic controller methods like `params`, `request`, `session`, etc.
Instead, you can take them as method arguments.

```ruby
def index(params)
  items = Item.order(:price).page(params[:page])
  { locals: { items: items } }
end
```

ActionHandler automatically finds and provides desired values by matching their name.
Keyword arguments are also supported.

This feature is heavily inspired by **[ActionArgs][github_action_args]**.

[github_action_args]: https://github.com/asakusarb/action_args

### Built-in injectable arguments

- `params`
- `request`
- `cookies`
- `response`
- `flash`
- `session`
- `logger`
- `reset_session` (proc)
- `format` (`request.format`)

## Define custom arguments

In addition to built-in arguments, You can define custom arguments as well.
There are two ways to define arguments by your own.

### Define arguments inside of handlers

By including `ActionHandler::Equip`, you can use the `arg` method in a handler class.

```ruby
class ProductsHandler
  include ActionHandler::Equip

  arg(:code) do |ctrl|
    ctrl.params[:product_code]
  end

  arg(:some_status) do |ctrl|
    ctrl.session[:some_status]
  end

  def show(code, some_status)
    product = find_product(code, some_status)
    { locals: { product: product } }
  end
  
  # ...
end
```

The `arg` method takes an argument name and a factory block.
The block takes a controller instance so you can access any data it has.

#### Use `args_params` to get params

Since accessing some part of `params` is so common, we provide a simpler way.
You can define parameter arguments by `args_params`.

```ruby
class UsersHandler
  include ActionHandler::Equip

  args_params :id, :theme

  # The above is same as these:
  # arg(:id) { |ctrl| ctrl.params[:id] }
  # arg(:theme) { |ctrl| ctrl.params[:theme] }

  def show(id, theme)
    user = User.find(id)
    { locals: { user: user, theme: theme } }
  end
end
```

Also you can pass permitted fields.

```ruby
# params.require(:user).permit(:id, :name ,:age)
args_params user: %i[id name age]
```

### Define arguments supplier class

Another way to define custom arguments is creating an arguments supplier class.
This is useful when you want to use same arguments in multiple handlers.

In a class, you define arguments as methods that take a controller instance.

```ruby
class SessionArgs
  def current_user(ctrl)
    id = ctrl.session[:user_id]
    User.find_by(id: id)
  end

  def current_theme(ctrl)
    Theme.from_str(ctrl.session[:current_theme])
  end
end
```

To use the supplier class, pass the instance(s) to `args`.

```ruby
class SecretPageHandler
  include ActionHandler::Equip

  args SessionArgs.new

  def index(current_user, current_theme)
    if current_user.nil?
      return { status: :not_found, plain: "We have no secret." }
    end
    { loclas: { user: current_user, theme: current_theme } }
  end
end
```

Of course `arg` and `args` can be used together. If they define a same name argument, the block defined by `arg` is used.
