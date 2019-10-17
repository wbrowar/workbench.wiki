[Gridsome](https://gridsome.org) is a Vue-based framework for creating static sites (like Gatsby for React). Gridsome relies heavily on Webpack to process its files, so the `build.js` script is not used to process CSS and JS files.

When a Gridsome project is created, its framework files are placed into a `src` directory along with a few config files. The `_source` directory includes SCSS, JS, and SVG files, but because they aren’t used in Gridsome, all template files are omitted.

The `prebuild.js` script is used to prepare files before they are processed by Gridsome’s `develop` and `build` commands.