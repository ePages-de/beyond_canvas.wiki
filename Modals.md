Beyond Canvas modals are built to make easy to work with them. Here are a few things to keep in mind:

* Modals are built with HTML, CSS, and JavaScript. They’re positioned over everything else in the document and remove scroll from the `<body>` so that modal content scrolls instead.
* Clicking on the modal "backdrop" will **NOT** close the modal.
* Beyond Canvas only supports one modal window at a time.
* In case a large content is loaded on the `.modal__body`, scrolling is automatically loaded.

> Be sure to include some button (`<button>`), link (`<a>`) or similar with `data-dismiss="modal"` attribute in order to dismiss the modal.

> Modals use `position: fixed`, which can sometimes be a bit particular about its rendering. Whenever possible, place your modal HTML in a top-level position to avoid potential interference from other elements.

#### Example:

```html
<button type="button" class="button__solid--primary" data-toggle="modal" data-target="#myModal">
  Open modal
</button>

<div class="modal" id="myModal">
  <div class="modal__dialog">
    <div class="modal__content">
      <div class="modal__header">
        <h4 class="modal__title">Modal title</h4>
        <span class="modal__close" data-dismiss="modal"></span> <!-- This generates a `x` placed on the top right corner -->
      </div>
      <div class="modal__body">
        <!-- Modal content goes here -->
      </div>
      <div class="modal__footer">
        <button type="button" class="button__solid--secondary" data-dismiss="modal">Close</button>
        <button type="button" class="button__solid--primary">Save changes</button>
      </div>
    </div>
  </div>
</div>
```
