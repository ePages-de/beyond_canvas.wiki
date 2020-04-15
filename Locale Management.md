## Installation

The locale management is one of the _out of the box_ features of Beyond Canvas.

If you have `I18n` installed and more than one locales set on the `available_locales` attribute, the locale switch select box will be automatically displayed on all views using a Beyond Canvas layout.

## How it works

Every time a page is requested, Beyond Canvas will try to find a cookie called `locale`. If no locale is set, it will find a browser compatible locale and set it to the cookie. If the cookie `locale` is set, it will use that locale to translate the app.

## Customization

If your app supports multiple locales as the following example

```ruby
# config/application.rb

module YourAppName
  class Application < Rails::Application
    ...
    config.i18n.load_path += Dir[Rails.root.join('config/locales/**/*.{rb,yml}')]
    config.i18n.available_locales = [:en, :de]
    config.i18n.default_locale = :en
    ...
  end
end
```

Beyond Canvas will display `en` and `de` values on the `<select>` input options. If yu want to display custom language names, just add the locale translations to your locale files as follows:

```yml
# config/locales/de.yml

de:
  locales:
    de: Deutsch
    en: Englisch
```

```yml
# config/locales/en.yml

en:
  locales:
    de: German
    en: English
```
