## Installation

1. Add this line to your application's Gemfile:

    ```ruby
    gem 'beyond_canvas'
    ```

1. Then execute:

    ```shell
    $ bundle install
    ```

1. Next, you need to run the generator:

    1. If you want to use webpacker:

        ```shell
        $ rails generate beyond_canvas:install
        ```

    1. If you want to use sprockets:

        ```shell
        $ rails generate beyond_canvas:install --skip-webpacker
        ```

    At this point, a number of instructions will appear in the console.

    The generator will install two initializer files, one for `BeyondCanvas` and the second one for `BeyondApi` (`config/initializers/beyond_canvas.rb`, `config/initializers/beyond_api.rb`). It is really important that you [take a look at them](Beyond-Canvas-Initializer) to adapt all configuration options to fit your needs.

1. Last but not least you need to run the database migration:

    ```shell
    $ rails db:migrate
    ```

1. You should restart your application after changing any configuration option, otherwise you will run into strange errors.

## Helpers

Beyond Canvas will create some helpers to use inside your controllers and views:

* For the current signed-in shop, this helper is available:

    ```ruby
    current_shop
    ```

* To verify if a shop is logged in, use the following helper:

    ```ruby
    logged_in?
    ```

## Strong Parameters

When you customize your own views, you may end up adding new attributes to forms.

In case you want to permit additional parameters, you can do so using a simple before action in your `ApplicationController`:

```ruby
class ApplicationController < ActionController::Base
  before_action :configure_permitted_parameters, if: :beyond_canvas_controller?

  protected

  def configure_permitted_parameters
    beyond_canvas_parameter_sanitizer.permit(:your_app_client_id, :your_app_client_secret)
  end
end
```

## Configuring views

We built Beyond Canvas to help you quickly develop a Beyond application. However, we don't want to be in your way when you need to customize it.

Since Beyond Canvas is an engine, all its views are packaged inside the gem. These views will help you get started, but after some time you may want to change them. If this is the case, you just need to invoke the following generator, and it will copy all views to your application:

```shell
$ rails generate beyond_canvas:views
```

## Configuring controllers

If the customization at the views level is not enough, you can customize each controller by following these steps:

1. Run the custom controller generator:

    ```shell
    $ rails generate beyond_canvas:controller
    ```

1. Tell the router to use this controller:

    ```ruby
    beyond_canvas_routes custom_controller: true
    ```

1. Finally, change or extend the desired controller actions.
