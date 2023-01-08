You have 2 options:

## Downloading and importing the script. (Easy way...?)

Download any .m.js file. If you don't want to use the library as a module (make everything available globally, as if it was an inline script), also download the corresponding .js file, either minimized or not.

Put it/them in the same folder, in your server's file system.

Import **either one** via a `script` tag:
```html
<script src="your/path/to/c3tools.js" type="module"></script>
```
**.js and .m.js both need to have `type="module"`.**

The minified version is recommended for production.

## Using unpkg (Recommended way)

Include the following tag in your markup:

```html
<script src="https://unpkg.com/@c3r38r170/c3tools" type="module"></script>
```

You can (and should) specify a version in the URL: `https://unpkg.com/@c3r38r170/c3tools@1.2.0`

Or a [range of versions](https://docs.npmjs.com/about-semantic-versioning#using-semantic-versioning-to-specify-update-types-your-package-can-accept): `https://unpkg.com/@c3r38r170/c3tools@^1`

The default file is the minified js file. You can specify a file in the URL: `https://unpkg.com/@c3r38r170/c3tools/c3tools-min.m.js` This would bring you the latest `c3tools-min.m.js` file.

I recommend specifying a mayor release and accepting minor updates. I promise to try to keep sensible versions.

You can find more info in [unpkg's site](https://unpkg.com/).

See [Tags](../../tags) for the latest versions.