Variables:
- W: A shortcut for the `window` object.
- D: A shortcut for the `window.document` object.
- B: A shortcut for the `window.document.body` object. It is set at the DOMContentLoaded event firing.

Functions:
- gEt(id): A wrapper for `document.getElementId`.
- SqS(selector,{n,from}): A wrapper for querySelector and querySelectorAll. Uses some logic to use specific getElement* functions if possible.