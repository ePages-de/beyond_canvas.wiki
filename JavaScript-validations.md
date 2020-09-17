If you are using a JavaScript validation tool such as the [jQuery Validation Plugin](https://jqueryvalidation.org/) (this is the one we recommend), you can use the `input__error` error class for using the same styles that are used in `BeyondCanvas::FormBuilder`. You should also call `hideSpinner()` and `enableActionElements()` functions in case of failure in order to restore the buttons to their defaults.

Here's how you can do so in case you are using the _jQuery Validation Plugin_:

```js
$('#myform').validate({
  errorClass: 'input__error',
  invalidHandler: function () {
    hideSpinner();
    $.restoreActionElements();
  }
});
```
