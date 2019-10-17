- All of the JS is configured to be compiled using [Webpack](https://webpack.js.org/).
- JS will be compiled for both modern browsers and legacy browsers. The modern JS will be based around using ES6 Modules, whereas the legacy JS will include polyfills and JS transpiled for older browsers.

## Using Webpack
For Javascript files, Webpack is used to uglify, transpile, and concatenate our files into bundles. It pulls directly from `_source/_js/` and `node_modules` and creates single Javascript files in `public/js/`.

Currently, there is one file, `app.js`, but if you need to split out code into additional bundles, you can configure Webpack's entries in the `package.json` file. To add another Javascript file, modify the `webpack.entries.js` object.