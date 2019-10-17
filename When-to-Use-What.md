## During Development
- At any given time, run `npm run dev` to reprocess JS, SCSS, templates, SVG icons, and image files.
- Every time you begin to write code, run `npm run watch` first. This will run `npm run dev`, then watch the `_source` folder and update theme files as you save them.

## Staging and Testing
- If you would like to see what a production build looks like, run `npm run prod` locally. `npm run prod` includes extra tasks, such as Babel transpiling and uglification of Javascript files. While these may not be needed for better performance on a staging server, these tasks might slightly change the code enough to cause bugs to appear.
- If you are using CI to deploy your project, run `npm run deploy`—every time—before deploying to a staging server. This will do the same thing as running `npm run prod`, but it removes build files that will ultimately be built during deployment.
- Running `npm run prod` or `npm run deploy` cleans out all CSS, JS, SVG, templates, and image files and replaces them with fresh builds.
- `npm run prod` and `npm run deploy` also creates favicons and adds Critical CSS.

## Going Live
- To push files to production, run the `npm run deploy` task on the appropriate branche (usually `master`). This will increase the version number in the `package.json` file, which will cause cache-busting to occur on static files that are loaded using version number parameters.

## Publishing a New Release
- For Craft plugins, use `npm run pub` to do a production build and then move a copy of your project from `development` to `release`. These values must be set in your `package.json` file before running `npm run pub`.