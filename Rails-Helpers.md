## Notices

<!-- notice_success -->

<details>
  <summary>notice_success</summary>

  #### Example:

  ```ruby
  <%= notice_success 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.', class: 'notice-text' %>
  ```

  ```ruby
  <%= notice_success class: 'notice-text' do %>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
  <% end %>
  ```

  ![notice_success](images/rails_helpers/notice_success.png)
</details>

<!-- notice_info -->

<details>
  <summary>notice_info</summary>

  #### Example:

  ```ruby
  <%= notice_info 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.', class: 'notice-text' %>
  ```

  ```ruby
  <%= notice_info class: 'notice-text' do %>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
  <% end %>
  ```

  ![notice_info](images/rails_helpers/notice_info.png)
</details>

<!-- notice_warning -->

<details>
  <summary>notice_warning</summary>

  #### Example:

  ```ruby
  <%= notice_warning 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.', class: 'notice-text' %>
  ```

  ```ruby
  <%= notice_warning class: 'notice-text' do %>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
  <% end %>
  ```

  ![notice_warning](images/rails_helpers/notice_warning.png)
</details>

<!-- notice_error -->

<details>
  <summary>notice_error</summary>

  #### Example:

  ```ruby
  <%= notice_error 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.', class: 'notice-text' %>
  ```

  ```ruby
  <%= notice_error class: 'notice-text' do %>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
  <% end %>
  ```

  ![notice_error](images/rails_helpers/notice_error.png)
</details>

## Other helpers

<!-- logo_image_tag -->

<details>
  <summary>logo_image_tag</summary>

  Uses `inline_svg_tag` or `image_tag` depending on the image format. It also adds `class: 'logo'` and `alt: 'logo'` attributes.

  #### Example:

  ```ruby
  <%= logo_image_tag 'logo.svg' %>
  ```

  ```ruby
  <%= logo_image_tag 'logo.png' %>
  ```
</details>
