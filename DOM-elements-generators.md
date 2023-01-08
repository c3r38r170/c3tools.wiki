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

## Logical module
`DOMGenerators`

## Some definitions:
### Element representation
- A string containing the tag name. Example: `'DIV'`
- An array, containing the `createElement` parameters in order. (Or that is, as if they were passed to `createElement`.) Example: `['DIV', {class:'container'}]`
- An actual existing element. Example: Idk, the return of [gEt](DOM-querying#getid) or something.
### Element representation properties
This is an object that holds the attributes of the element to be created.

It should contain the values as if they were set from JS (`disabled:true`, `onclick:function(e){ /*...*/ }`, `colSpan:5`).

There are, however, some shorthands or custom properties:
- `children`: An array of element representations. It's important it is an array, for example `['SPAN',{innerText:'A span.'}]` wouldn't work, you'd have to wrap that in square brackets like `[['SPAN',{innerText:'A span.'}]]`. If you just want to add a single child, use the 2nd or 3rd index of the array (`['DIV','SPAN']` or `['DIV',{class:'cool-div'},'SPAN']`, respectively).
- `finalFun`: A function that will be executed on the element once it's created. If it's not an arrow function, it will have the newly created element as the context (*this*).
- **on[event]**: For the events (and also `finalFun`) you can pass either:
  - a function, arrow or not.
  - a string containing the name of a global function. It then goes something like, for example, `newElem.onclick=window[value]`.
  - a string containing the body of the function. It will be create, because why not.
- `class`: A single class name.
- `classList`: An array of class names. Both class and classList work independently.
- `dataset`: An object that will be maped to the element's dataset DOMStringMap.
- `style`: Another object that will be maped to the element. You kinda can say this is CSS in JS, depends on your use case.

If you use `innerHTML`, and it has a `script` element, it won't be executed. Yet.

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
### `addElement(parent, ...children)`
This accepts an element, usually already in de DOM, but it just has to be an HTMLElement, and as many children as you want in any representation accepted as described above.

Example:
```js
addElement(SqS('nav')
  ,['A',{href:'/inicio', innerText:'Inicio'}]
  ,['A',{href:'/personal', innerText:'Personal'}]
  ,['A',{href:'/musica', innerText:'Música'}]
);
/*
This would grab the first nav element and append to it 3 anchors, as show below:
<nav>
  <a href="/inicio">Inicio</a>
  <a href="/personal">Personal</a>
  <a href="/musica">Música</a>
</nav>
*/
```
This function ignores if the parent element has children already, it appends the new ones and the end.