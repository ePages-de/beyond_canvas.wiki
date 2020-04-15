## Form builder

Beyond Canvas comes with it's own form builder that provides you input fields with extended functionality and css styles (e.g. for displaying error messages per field).

If you want to make use of the Beyond Canvas form builder, just add `builder: BeyondCanvas::FormBuilder` to your form as follows:

```ruby
<%= form_for @resource, builder: BeyondCanvas::FormBuilder do |f| %>
```

## Input fields

Beyond Canvas' form fields support some extended custom attributes to make the creation of forms easy. Here you can find a list of all input fields that are included on Beyond Canvas and the extended custom attributes or data attributes they support:

#### `email_field`, `text_field`, `number_field`, `password_field`, `file_field`

| Custom attribute | Description | Default |
|-|-|-|
| `label` | Used for displaying the attribute name. Shown above the input field itself. | Field attribute name |
| `hint` | Used for displaying extra information about the input field (e.g. Max size of a file). Displayed under the input field itself. | `nil` |

**Example:**

```ruby
<%= f.password_field :password, label: 'Your password', hint: 'Must contain letters and numbers' %>
```

#### `file_field`

| Custom data attribute | Description | Default |
|-|-|-|
| `button_text` | Text displayed on the button. | `'Choose file'` |
| `no_file_text` | Text displayed when no file is selected yet. | `'No file chosen'` |
| `multiple_selection_text` | Text displayed when multiple files are selected. `{count}` is replaced by the number of the selected files. | `'{count} files selected'` |

**Example:**

```ruby
<%= f.text_field :avatar, label: 'Your avatar', hint: 'Max. 100MB', data: { button_text: 'Choose avatar', no_file_text: 'No avatar chosen' } %>
```

> Beyond Canvas' custom attributes and data attributes can be combined with other regular attributes, such us `class`

## JavaScript validations

If you are using a JavaScript validation tool such us [jQuery Validation Plugin](https://jqueryvalidation.org/) (this is the one we recommend), you can use the `input__error` error class for using the same styles `BeyondCanvas::FormBuilder` does.

In case you are using the _jQuery Validation Plugin_, you can do it as follows:

```js
$('#myform').validate({
  errorClass: 'input__error'
});
```
