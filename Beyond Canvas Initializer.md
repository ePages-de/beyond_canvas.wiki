The following list includes all customizable options that the initializer file created during the installation process (`config/initializers/beyond_canvas.rb`) offers, as well as a description and their default values:

| Option | Description | Default |
|-|-|-|
| `namespace` | The namespace where the Engine is going to be mounted. | `'/'`
| `open_app_url` | The url where the app user is redirected after a successful authorization. | `nil` |
| `cockpit_app` | Set if your app ig going to run as a cockpit app. If you are not sure about this, please contact apps@epages.com. | `false` |
| `preinstalled` | Set if your app is going to be preinstalled on packages. This means that your app is [going to be called](https://developer.epages.com/beyond-docs/#authentication) during the creation of the shop (so the app automatically identifies the user) and then redirected to the `open_app_url` once the suer opens the app. If you are not sure about this, please contact apps@epages.com. | `false` |
| `debug_mode` | Enables the available debug mode Beyond Canvas offers. This options displays a parameter debug as well as some custom Beyond Canvas logs. | `false` |
| `site_title` | The title of the site. Displayed on several layouts. | [Humanized](https://apidock.com/rails/String/humanize) application class name |
| `site_logo` | An optional image to be displayed instead of `site_title`. Displayed on several layouts. | `nil` |
| `favicon` | The favicon of the site. | `nil` |
| `register_menu_item` | The menu items that will be displayed on the top of your app. | `nil` |
| `register_stylesheet` | Adds more stylesheet files. | `beyond_canvas.css` |
| `register_javascript` | Adds more javascript files. | `beyond_canvas.js` |
| `skip_webpacker` | Defines whether Beyond canvas should use Webpacker or Sprockets. | (`true`\|`false`) (automatically generated) |
| `encryption_key` | The key used to encrypt the `beyond_access_token` and `beyond_refresh_token`. | `SecureRandom.hex(32)` |
