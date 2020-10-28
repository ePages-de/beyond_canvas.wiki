[`BeyondCanvas::FormBuilder`](Form-Builder)' form fields support some extended attributes to facilitate the creation of forms. These custom attributes and custom data attributes can be combined with other regular attributes, such us `class`.

Here you can find a list of all input fields that are included in Beyond Canvas and the extended custom attributes or custom data attributes they support:

<!-- check_box -->

### `check_box`

![checkbox_unchecked](images/input_fields/checkbox_unchecked.png)

![checkbox_checked](images/input_fields/checkbox_checked.png)

<details>
  <summary>More info</summary>

  #### Supported custom attributes

  | Custom attribute | Description | Default |
  |-|-|-|
  | `label` | Used for displaying the attribute name. Shown above the input field itself. | [Humanized](https://apidock.com/rails/String/humanize) field attribute name |
  | `hint` | Used for displaying extra information for the input field (e.g. Max size of a file). Displayed below the input field itself. | `nil` |

  #### Code example:

  ```ruby
  <%= f.check_box :terms_and_conditions, label: 'I accept the terms and conditions' %>
  ```
</details>

---

<!-- email_field -->

### `email_field`

![email_field](images/input_fields/email_field.png)

<details>
  <summary>More info</summary>

  #### Supported custom attributes

  | Custom attribute | Description | Default |
  |-|-|-|
  | `label` | Used for displaying the attribute name. Shown above the input field itself. | [Humanized](https://apidock.com/rails/String/humanize) field attribute name |
  | `hint` | Used for displaying extra information for the input field (e.g. Max size of a file). Displayed below the input field itself. | `nil` |

  #### Code example:

  ```ruby
  <%= f.email_field :email, label: 'Your email' %>
  ```
</details>

---

<!-- file_field -->

### `file_field`

![file_field](images/input_fields/file_field.png)

<details>
  <summary>More info</summary>

  #### Supported custom attributes

  | Custom attribute | Description | Default |
  |-|-|-|
  | `label` | Used for displaying the attribute name. Shown above the input field itself. | [Humanized](https://apidock.com/rails/String/humanize) field attribute name |
  | `hint` | Used for displaying extra information for the input field (e.g. Max size of a file). Displayed below the input field itself. | `nil` |
  | `button_text` | The text displayed on the button. | `'Choose file'` |
  | `no_file_text` | The text displayed if no file is selected. | `'No file chosen'` |
  | `multiple_selection_text` | The text displayed if multiple files are selected. `{count}` is replaced by the number of selected files. | `'{count} files selected'` |

  #### Code example:

  ```ruby
  <%= f.file_field :avatar, label: 'Your avatar', hint: 'Max. 100MB', data: { button_text: 'Choose avatar', no_file_text: 'No avatar chosen' } %>
  ```
</details>

---

<!-- number_field -->

### `number_field`

![number_field](images/input_fields/number_field.png)

<details>
  <summary>More info</summary>

  #### Supported custom attributes

  | Custom attribute | Description | Default |
  |-|-|-|
  | `label` | Used for displaying the attribute name. Shown above the input field itself. | [Humanized](https://apidock.com/rails/String/humanize) field attribute name |
  | `hint` | Used for displaying extra information for the input field (e.g. Max size of a file). Displayed below the input field itself. | `nil` |

  #### Code example:

  ```ruby
  <%= f.number_field :age, label: 'Your age' %>
  ```
</details>

---

<!-- password_field -->

### `password_field`

![password_field](images/input_fields/password_field.png)

<details>
  <summary>More info</summary>

  #### Supported custom attributes

  | Custom attribute | Description | Default |
  |-|-|-|
  | `label` | Used for displaying the attribute name. Shown above the input field itself. | [Humanized](https://apidock.com/rails/String/humanize) field attribute name |
  | `hint` | Used for displaying extra information for the input field (e.g. Max size of a file). Displayed below the input field itself. | `nil` |

  #### Code example:

  ```ruby
  <%= f.password_field :password, label: 'Your password', hint: 'Must contain letters and numbers.' %>
  ```
</details>

---

<!-- radio_button -->

### `radio_button`

![radio_button](images/input_fields/radio_button.png)

<details>
  <summary>More info</summary>

  #### Supported custom attributes

  | Custom attribute | Description | Default |
  |-|-|-|
  | `label` | Used for displaying the attribute name. Shown above the input field itself. | [Humanized](https://apidock.com/rails/String/humanize) field attribute name |
  | `hint` | Used for displaying extra information for the input field (e.g. Max size of a file). Displayed below the input field itself. | `nil` |

  #### Code example:

  ```ruby
  <%= f.radio_button :stock, 10, label: '10 items', checked: true %>
  <%= f.radio_button :stock, 20, label: '20 items' %>
  <%= f.radio_button :stock, 30, label: '30 items' %>
  ```
</details>

---

<!-- text_field -->

### `text_field`

![text_field](images/input_fields/text_field.png)

<details>
  <summary>More info</summary>

  #### Supported custom attributes

  | Custom attribute | Description | Default |
  |-|-|-|
  | `label` | Used for displaying the attribute name. Shown above the input field itself. | [Humanized](https://apidock.com/rails/String/humanize) field attribute name |
  | `hint` | Used for displaying extra information for the input field (e.g. Max size of a file). Displayed below the input field itself. | `nil` |

  #### Code example:

  ```ruby
  <%= f.text_field :name, label: 'Your name' %>
  ```
</details>

---

<!-- select -->

### `select`

![select](images/input_fields/select.png)

<details>
  <summary>More info</summary>

  #### Supported custom attributes

  | Custom attribute | Description | Default |
  |-|-|-|
  | `label` | Used for displaying the attribute name. Shown above the input field itself. | [Humanized](https://apidock.com/rails/String/humanize) field attribute name |
  | `hint` | Used for displaying extra information for the input field (e.g. Max size of a file). Displayed below the input field itself. | `nil` |

  #### Code example:

  ```ruby
  <%= f.select :locale, options_for_select([['German', 'de-DE'], ['UK English', 'en-GB']]), {}, label: 'Select your preferred locale' %>
  ```
</details>
