## Form builder

Beyond Canvas comes with it's own form builder that provides you input fields with extended functionality and css styles.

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

#### `file_field`

| Custom data attribute | Description | Default |
|-|-|-|
| `button_text` | Text displayed on the button. | `'Choose file'` |
| `no_file_text` | Text displayed when no file is selected yet. | `'No file chosen'` |
| `multiple_selection_text` | Text displayed when multiple files are selected. `{count}` is replaced by the number of the selected files. | `'{count} files selected'` |
