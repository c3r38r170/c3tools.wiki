You have available every function and variable, plus the logical modules as objects, **plus** a wrapper called `c3tools` that's an object that includes all modules.

If you use the library as a module, you can import whatever you want.

```js
import { c3tools, DOMQuerying, SqS } from 'https://unpkg.com/@c3r38r170/c3tools@1.3.1/c3tools-min.m.js';

console.log( c3tools.DOMQuerying == DOMQuerying ); // true

console.log( DOMQuerying.SqS == SqS ); // true
```

If you use the library as an inline script, you'll have every variable, function, logical module and `c3tools` right in your `window`.