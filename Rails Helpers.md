## Notices

<!-- notice_success -->

### `notice_success`

![notice_success](images/rails_helpers/notice_success.png)

<details>
  <summary>More info</summary>

  #### Example:

  ```ruby
  <%= notice_success 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.', class: 'notice-text' %>
  ```

  ```ruby
  <%= notice_success class: 'notice-text' do %>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
  <% end %>
  ```

</details>

---

<!-- notice_info -->

### `notice_success`

![notice_info](images/rails_helpers/notice_info.png)

<details>
  <summary>More info</summary>

  #### Example:

  ```ruby
  <%= notice_info 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.', class: 'notice-text' %>
  ```

  ```ruby
  <%= notice_info class: 'notice-text' do %>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
  <% end %>
  ```
</details>

---

<!-- notice_warning -->

### `notice_warning`

![notice_warning](images/rails_helpers/notice_warning.png)

<details>
  <summary>More info</summary>

  #### Example:

  ```ruby
  <%= notice_warning 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.', class: 'notice-text' %>
  ```

  ```ruby
  <%= notice_warning class: 'notice-text' do %>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
  <% end %>
  ```
</details>

---

<!-- notice_error -->

### `notice_error`

![notice_error](images/rails_helpers/notice_error.png)

<details>
  <summary>More info</summary>

  #### Example:

  ```ruby
  <%= notice_error 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.', class: 'notice-text' %>
  ```

  ```ruby
  <%= notice_error class: 'notice-text' do %>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
  <% end %>
  ```
</details>

## Other helpers

<!-- logo_image_tag -->

### `logo_image_tag`

<details>
  <summary>More info</summary>

  Uses `inline_svg_tag` or `image_tag` depending on the image format. It also adds `class: 'logo'` and `alt: 'logo'` attributes.

  #### Example:

  ```ruby
  <%= logo_image_tag 'logo.svg' %>
  ```

  ```ruby
  <%= logo_image_tag 'logo.png' %>
  ```
</details>
