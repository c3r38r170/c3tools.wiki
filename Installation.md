For the files, you can download them and use them locally or use the CDN. If you download the file/s, just replace the examples with your local path equivalent.

You have 2 options, either use the library as an **inline script** or an **ES6 module**.

<details>
<summary><h2>ES6 module (cool way)</h2></summary>
Use the .m.js file.

Remember this can only be done inside a JS module file.
```javascript
import { SqS, DOMQuerying as c3t } from 'https://unpkg.com/@c3r38r170/c3tools/c3tools-min.m.js';

console.log(SqS('p',{n:c3t.ALL})); // Every paragraph.
```

</details>

<details>
<summary><h2>inline script (faster to tinker with way / compatible with non-module scripts)</h2></summary>

This will make everything available globally, explicitly defining everything as a `window` property. You can check the code.

Just reference the .js file.

```html
<script src="https://unpkg.com/@c3r38r170/c3tools/c3tools-min.js" type="module"></script>
```

If you are using local files, you'll need the chosen .js and the minified .m.js in the same folder.

You still need to `type="module"`.

</details>

<details>
<summary><h3>About unpkg (CDN)</h3></summary>

You can (and should) specify a version in the URL: `https://unpkg.com/@c3r38r170/c3tools@1.3.1/`

Or a [range of versions](https://docs.npmjs.com/about-semantic-versioning#using-semantic-versioning-to-specify-update-types-your-package-can-accept): `https://unpkg.com/@c3r38r170/c3tools@^1`

The default file is the minified **.js** (inline) file. You can specify a file in the URL: `https://unpkg.com/@c3r38r170/c3tools/c3tools-min.m.js` This would bring you the latest `c3tools-min.m.js` file.

I recommend specifying a mayor release and accepting minor updates. I promise to try to keep sensible versions.

You can find more info in [unpkg's site](https://unpkg.com/).

</details>

See [Tags](../../tags) for the latest versions.