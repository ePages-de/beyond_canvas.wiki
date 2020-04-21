## Form builder

Beyond Canvas comes with its own form builder that provides input fields with extended functionality and CSS styles (e.g. for displaying validation error messages for input fields).

If you'd like to make use of the Beyond Canvas form builder, add `builder: BeyondCanvas::FormBuilder` to your form as follows:

```ruby
<%= form_for @resource, builder: BeyondCanvas::FormBuilder do |f| %>
```

## Input fields

Beyond Canvas' form fields support some extended attributes to facilitate the creation of forms. These custom attributes and custom data attributes can be combined with other regular attributes, such us `class`.

Here you can find a list of all input fields that are included in Beyond Canvas and the extended custom attributes or custom data attributes they support:

#### `email_field`, `text_field`, `number_field`, `password_field`, `file_field`

| Custom attribute | Description | Default |
|-|-|-|
| `label` | Used for displaying the attribute name. Shown above the input field itself. | Field attribute name |
| `hint` | Used for displaying extra information for the input field (e.g. Max size of a file). Displayed below the input field itself. | `nil` |

**Example:**

```ruby
<%= f.password_field :password, label: 'Your password', hint: 'Must contain letters and numbers.' %>
```

#### `file_field`

| Custom data attribute | Description | Default |
|-|-|-|
| `button_text` | The text displayed on the button. | `'Choose file'` |
| `no_file_text` | The text displayed if no file is selected. | `'No file chosen'` |
| `multiple_selection_text` | The text displayed if multiple files are selected. `{count}` is replaced by the number of selected files. | `'{count} files selected'` |

**Example:**

```ruby
<%= f.text_field :avatar, label: 'Your avatar', hint: 'Max. 100MB', data: { button_text: 'Choose avatar', no_file_text: 'No avatar chosen' } %>
```

## JavaScript validations

If you are using a JavaScript validation tool such as the [jQuery Validation Plugin](https://jqueryvalidation.org/) (this is the one we recommend), you can use the `input__error` error class for using the same styles that are used in `BeyondCanvas::FormBuilder`.

Here's how you can do so in case you are using the _jQuery Validation Plugin_:

```js
$('#myform').validate({
  errorClass: 'input__error'
});
```
