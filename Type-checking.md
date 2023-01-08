## Logical module
`TypeChecking`

## Variables:
### Types
An enumeration representing different types of the language, mainly for comparison and use in the `is` and `whatIs` functions.

## Functions:
### `is(variable, type)`
Accepts any variable and a Types element, and returns a boolean whose value depends on wether the variable is of said type or not.
```js
let variable=5;

is(variable,Types.NUMBER);
//false
```
### `whatIs(variable)`
Returns an element of the Types enum representing the type of the variable.
```js
let love=42;

whatIs(love);
//0
whatIs(love)==Types.NUMBER;
//true
```
## Disclaimer
These variables and functions are just for their use on the other parts of the library, but they are still available. (`whatIs` is not actually used but shhh)