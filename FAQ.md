### How to use `send_data` and `send_file`?

Not supported yet.

### How to do streaming response?

Not supported yet.

### Where should I put handlers?

There is no restriction about class placement.
Simply creating `app/handlers` and enabling autoloading for that directory is fine, for example.
Or you can put a handler in a controller file directly.

```ruby
# app/controllers/users_controller.rb

class UsersHandler
  # ...
end

class UsersController < ApplictionController
  use_handler { UsersHandler.new }
end
```

A big downside of this pattern is that Rails cannot autoload handlers because this violates [Rails autoloading constants rule](https://guides.rubyonrails.org/autoloading_and_reloading_constants.html).
To autoload the handler, you need to reference `UsersController` or use `ActionHandler.autoload_handlers_from_controller_file`.

### Do unit tests for handlers replace E2E/integration tests?

Of course not. Integration tests check various components interaction and whole workflows, while handler tests confirm handlers work as expected in detail.