The following list includes all customizable options that the initializer file created during the installation process (`config/initializers/beyond_canvas.rb`) offers, as well as a description and their default values:

| Option | Description | Default |
|-|-|-|
| `public_logo` | The logo that will be displayed when using the `beyond_canvas/public` layout. Accepts any string supported by the `image_tag`'s `source` parameter. Also supports `.svg` files. | `nil` |
| `stylesheet_link_tag` | The host application's main stylesheet file. The file is automatically loaded in the `<head>` section of the different layouts Beyond Canvas offers. If Turbolinks is installed, it will add the `'data-turbolinks-track' => true` attribute. | `'application'` |
| `javascript_include_tag` | The host application's main JavaScript file. The file is automatically loaded in the `<head>` section of the different layouts Beyond Canvas offers. If Turbolinks is installed, it will add the `'data-turbolinks-track' => true` attribute. | `'application'` |
