<details>
<summary>Historical context</summary>

Ok so this requires some backstory.

Back when I first started writing JS circa November 2018, I quickly got annoyed by
```js
let element=document.createElement("DIV");
element.classList.add("grid-stuff");
let firstChild=document.createElement("SPAN");
firstChild.innerText='Title of the Div';
element.append(firstChild);
```
That's a freaking lot of text.

So I came up with a way to express the elements structure and properties so I didn't have to define everything and assign new variables and stuff.

It had to have all the flexibility possible, so I made it recursive and accept many different ways te represent elements. I could send a very complicated description or I could simply send the tag name of the element I wanted there.

Many (MANY) versions were designed, and of course the latest (this one) is the best by now. Maybe I'll find a problem some day that requires some rethinking, but until then this is it. And this is good.

Right now, the above example would turn into:
```js
let element=createElement('DIV'
  ,{class:'grid-stuff'}
  ,[
    'SPAN'
    ,{innerText:'Title of the Div'}
  ]
);
```
Not as hot as it can get, but much better. I would write that in one line tbh, but many would complain.
<details>
<summary><sup><sub>Here it is anyways.</sub></sup></summary>

```js
let element = createElement('DIV',{class:'grid-stuff'}, ['SPAN',{innerText:'Title of the Div'}] );
// Space as you want.
```
Aaah, isn't that sexy?

</details>

So we have something here. The main div is split in the name and the options and the child, but the child is an array... so while developing it I made it accept the children, and existing elements, and a whole bunch of stuff as I went and needed. That's why it is the way it is. And it is not that bad.

</details>

## Some definitions:
### Element representation
- A string containing the tag name. Example: `'DIV'`
- An array, containing the `createElement` parameters in order. (Or that is, as if they were passed to `createElement`.) Example: `['DIV', {class:'container'}]`
- An actual existing element. Example: Idk, the return of [SqS](DOM-querying#sqsselector--nonly_one-fromd-) or something.
### Element representation properties
This is an object that holds the attributes of the element to be created.

It should contain the values as if they were set from JS (`disabled:true`, `onclick:function(e){ /*...*/ }`).

There are, however, some shorthands or custom properties:
- children:
## Functions
### `createElement(element, options, onlyChild)`
This one is the core of this section. Turns an element representation, its options (optional) and an another element representation (very optional) into an actual element.

```js
console.log( createElement( 'DIV', {id:'first'}, 'SPAN' ) );
// Will actually output `<div id="first"><span></span></div>`.
```

The important part of this function is the options parameter.

The options parameter is expected to be an options object, but an element representation is also accepted (as the only child).
```js
console.log( createElement( 'DIV', [ 'SPAN', {innerText:'I\'m the only child.'} ] ) );
// `<div><span>I'm the only child.</span></div>`.
```