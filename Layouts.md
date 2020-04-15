Beyond Canvas comes with different layouts you can use on your app.

Here you can find a list of all available layouts, use cases and an example image:

| Layout | Description | Use cases | Example
|-|-|-|-|
| `public` | <ul><li>If `public_logo` is set on the [initializer file](Initializer), it is displayed in the top of the card</li><li>`width: 94%; max-width: 531px;`</li></ul> | <ul><li>Views where the user is not logged in</li></ul> | [Example image](images/layouts/public.png) |

You can set the layout you want to use in the controller itself just adding `layout beyond_canvas/<your-prefered-layout>`.

In the following example we are setting the `beyond_canvas/public` layout to the `ApplicationController` so all controllers inheriting from `ApplicationController` will use the same layout.

```ruby
class ApplicationController < ActionController::Base
  layout 'beyond_canvas/public'
end
```
