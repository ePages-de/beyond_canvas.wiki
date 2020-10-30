Beyond Canvas comes with a mailer layout you can use for styling your emails. It is 100% responsive and compatible with the most famous email clients.

Together with the layout, you have some partials to render the email (see example bellow):

| Partial | Accepted variables |
|-|-|
| `beyond_canvas/mailer/text`| `&block` |
| `beyond_canvas/mailer/button`| `locals[:url]` (the url of the button) and `locals[:text]` (the text of the button) |

#### Example:

1. Set `layout 'beyond_canvas/mailer'` on your `ApplicationMailer`:

    ```ruby
    # app/mailers/application_mailer.rb

    class ApplicationMailer < ActionMailer::Base
      layout 'beyond_canvas/mailer'
    end
    ```

1. Create your mailer and method as usual:

    ```ruby
    # app/mailers/user_mailer.rb

    class UserMailer < ApplicationMailer
      def welcome_email
        # ...
      end
    end
    ```

1. Make use of the Beyond Canvas mailer partials on your mailer view:

    ```html
    <!-- app/views/user_mailer/welcome_email.html.erb -->

    <%= render 'beyond_canvas/mailer/text' do %>
      Welcome to our awesome app.
    <% end %>

    <%= render 'beyond_canvas/mailer/button', locals: { url: 'https://epages.com',
                                                        text: 'Check our website' } %>
    ```
