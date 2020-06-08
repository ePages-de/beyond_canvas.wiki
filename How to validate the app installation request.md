Beyond Canvas comes with a built in [controller callback][controller callback] you can use in order to verify that your request was not changed, and for sure has been provided by ePages and no external insecure party.

This callback will validate that all query parameters (`code`, `signature`, `return_url`, `api_url` and `access_token_url`) have been passed on the `GET` request ePages makes to your **Application Callback URL**. It will also validate the `signature` query parameter.

In case the request is not valid, it will raise a `400 Bad Request Error`.

#### Example:

Set your **Application Callback URL** to `https://<your-app-url>/shops/new` when creating your app.

On your `config/routes.rb` file add the route:

```ruby
Rails.application.routes.draw do
  resources :shops, only: :new
end
```

Now you can use `before_action :validate_app_installation_request!, only: :new` on your `app/controllers/shops_controller.rb` like so:

```ruby
class ShopsController < ApplicationController
  before_action :validate_app_installation_request!, only: :new

  def new
    @shop = Shop.new
  end
end
```

[controller callback]: https://api.rubyonrails.org/classes/AbstractController/Callbacks/ClassMethods.html
