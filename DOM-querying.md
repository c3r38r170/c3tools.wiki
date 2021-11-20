## Variables:
### `W`
A shortcut constant for the `window` object.
### `D`
A shortcut constant for the `window.document` object.
### `B`
A shortcut constant for the `window.document.body` object. It is set at the DOMContentLoaded event firing, so it's actually a var but treat it as a constant please.
### `ONLY_ONE`
A constant used for `SqS`' `n` destructured parameter. It's value is false and means to return the first match.
### `ALL`
A constant used for `SqS`' `n` destructured parameter. It's value is true and means to return every match.

## Functions
### `gEt(id)`
A wrapper for `document.getElementId`.
### `SqS(selector, { n=ONLY_ONE, from=D })`
A wrapper for querySelector and querySelectorAll. Stands for "SuperQuerySelector". Uses some logic to use specific getElement* functions if possible. Returns an array of elements (**not** a live NodeList or HTMLCollection) or a single element, depending on the specified `n`.

`n` is the ammount of results returned, just one, any number, or every element. For the order, see [Mozilla's documentation](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector).

`from` is the element whose subtree will be searched. It is ignored if the selector is just an id one or a name property selector (`[name="name"]`).
```js
SqS('.other-class');
// The first element with the class "other-class" in the element tree.
SqS('.class',{n:ALL});
// Every element with the class "class" as a live NodeList.
SqS('button',{n:ALL,from:formElement});
// All the button elements in the passed form.
SqS('.to-do-item span',{n:5});
// The first 5 span elements that are descendants of an element of class "to-do-item". Will return less if there are less than 5.
```