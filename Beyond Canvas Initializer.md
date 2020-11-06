The following list includes all customizable options that the initializer file (`config/initializers/beyond_canvas.rb`) created during the installation process offers, as well as a description and their default values:

| Option | Description | Default |
|-|-|-|
| `namespace` | The namespace where the engine is going to be mounted. | `'/'`
| `open_app_url` | The target link when selecting your app after a successful installation. | `nil` |
| `cockpit_app` | Indicates whether your app is a cockpit app. If you are not sure about this, please contact apps@epages.com. | `false` |
| `preinstalled` | Indicates whether your app is preinstalled for certain packages. This means that your app is [going to be called](https://developer.epages.com/beyond-docs/#authentication) during the creation of the shop (so the app automatically identifies the user) and then redirected to the `open_app_url` once the suer opens the app. If you are not sure about this, please contact apps@epages.com. | `false` |
| `debug_mode` | Indicates if the debug mode available in Beyond Canvas is activated. The debug mode displays a parameter debug as well as some custom Beyond Canvas logs. | `false` |
| `site_title` | The title of the site. Displayed on several layouts. | [Humanized](https://apidock.com/rails/String/humanize) application class name |
| `site_logo` | An optional image to be displayed instead of the `site_title`. Displayed on several layouts. | `nil` |
| `favicon` | The favicon of the site. | `nil` |
| `register_menu_item` | The menu items that will be displayed on the top of your app. | `nil` |
| `register_stylesheet` | Adds more stylesheet files. | `beyond_canvas.css` |
| `register_javascript` | Adds more javascript files. | `beyond_canvas.js` |
| `skip_webpacker` | Determines whether Beyond Canvas should use Webpacker or Sprockets. | (`true`\|`false`) (automatically generated) |
| `encryption_key` | The key used to encrypt the `beyond_access_token` and `beyond_refresh_token`. | `SecureRandom.hex(32)` |
