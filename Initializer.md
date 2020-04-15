Here you can find a detailed list of all customizable options that the initializer file created during the installation process (`config/initializers/beyond_canvas.rb`) has, as well as a description and their default values:

| Option | Description | Default |
|-|-|-|
| `public_logo` | The logo that will be displayed when using the `beyond_canvas/public` layout. It accepts any string supported by `image_tag`'s `source` parameter. It also supports `.svg` files. | `nil` |
| `stylesheet_link_tag` | Parent app's main stylesheet file. The file is automatically loaded on the `<head>` section of the different layouts Beyond Canvas offers. If Turbolinks is installed, it will add the `'data-turbolinks-track' => true` attribute. | `'application'` |
| `javascript_include_tag` | Parent app's main javascript file. The file is automatically loaded on the `<head>` section of the different layouts Beyond Canvas offers. If Turbolinks is installed, it will add the `'data-turbolinks-track' => true` attribute. | `'application'` |
