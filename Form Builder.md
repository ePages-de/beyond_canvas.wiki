Beyond Canvas comes with its own form builder that provides [input fields](Input-Fields) with extended functionality and CSS styles (e.g. for displaying validation error messages for input fields).

If you'd like to make use of the Beyond Canvas form builder, add `builder: BeyondCanvas::FormBuilder` to your form as follows:

```ruby
<%= form_for product, builder: BeyondCanvas::FormBuilder do |form| %>
  # ...
<% end %>
```


```ruby
<%= form_with model: product, local: true, builder: BeyondCanvas::FormBuilder do |form| %>
  # ...
<% end %>
```
