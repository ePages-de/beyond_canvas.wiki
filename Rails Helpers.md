Beyond Canvas offer various helpers that can be used within views.

## Notifications

Notifications will pop up in the upper right corner of your view. Depending on the use case, they can e.g. inform the user about a success or an error that occured.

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

### `notice_info`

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

## Statuses

The following helpers can be used as an indicator of the current status of e.g. products, orders, or processes.

<!-- status_good -->

### `status_good`

![status_good](images/rails_helpers/status_good.png)

<details>
  <summary>More info</summary>

  #### Example:

  ```ruby
  <%= status_good 'available', class: 'status-text' %>
  ```

  ```ruby
  <%= status_good class: 'status-text' do %>
    available
  <% end %>
  ```
</details>

---

<!-- status_warning -->

### `status_warning`

![status_warning](images/rails_helpers/status_warning.png)

<details>
  <summary>More info</summary>

  #### Example:

  ```ruby
  <%= status_warning 'low stock', class: 'status-text' %>
  ```

  ```ruby
  <%= status_warning class: 'status-text' do %>
    low stock
  <% end %>
  ```
</details>

---

<!-- notice_error -->

### `status_danger`

![status_danger](images/rails_helpers/status_danger.png)

<details>
  <summary>More info</summary>

  #### Example:

  ```ruby
  <%= status_danger 'out of stock', class: 'status-text' %>
  ```

  ```ruby
  <%= status_danger class: 'status-text' do %>
    out of stock
  <% end %>
  ```
</details>

---

<!-- status_neutral -->

### `status_neutral`

![status_neutral](images/rails_helpers/status_neutral.png)

<details>
  <summary>More info</summary>

  #### Example:

  ```ruby
  <%= status_neutral 'draft', class: 'status-text' %>
  ```

  ```ruby
  <%= status_neutral class: 'status-text' do %>
    draft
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

---

<!-- steps_list -->

### `steps_list`

![steps_list](images/rails_helpers/steps_list.png)

<details>
  <summary>More info</summary>

  #### Example:

  ```ruby
  <%= step_list 'This is how to create a custom app:', [
    {
      headline: 'Test shop',
      description: 'Get your free <href="https://signup.beyondshop.cloud/" class="link--primary">developer test shop</a>.'
    },
    {
      headline: 'Custom app',
      description: 'Add a custom app under Apps > Custom apps. Enter a name for your app. Select Save.'
    }
  ] %>
  ```
</details>
