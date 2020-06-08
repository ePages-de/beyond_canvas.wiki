The following list includes all customizable options that the initializer file created during the installation process (`config/initializers/beyond_canvas.rb`) offers, as well as a description and their default values:

| Option | Description | Default |
|-|-|-|
| `site_title` | The title that is displayed on the main layout. | `<%= Rails.application.class.name.split("::").first.humanize %>` |
| `site_logo` | An optional image to be displayed instead of `site_title`. | `nil` |
| `favicon` | The favicon of the site. | `nil` |
| `register_stylesheet` | Extra stylesheet files to be loaded. | `beyond_canvas.css` |
| `register_javascript` | Extra javascript files to be loaded. | `beyond_canvas.js` |
| `skip_webpacker` | Sets whether Webpacker or Sprockets is used for managing the assets. | (`true`\|`false`) (automatically generated) |
