- During installation you will be asked to select which components you would like to use in your project. The components will appear in the `_source/_components/` directory.
- Components can include the following file:
  - *`.ejs`* - Used to include the component via [EJS](http://ejs.co)
  - *`.scss`* - Styles for the component
  - *`.twig`* - A twig version that can be included via Twig `{{ component.c('COMPONENT_HANDLE', config) }}`
  - *`.vue`* - A [Vue](https://vuejs.org) single file component file
  - *`demo.ejs`* - An EJS file used to demonstrate the component‘s styling and functionality in the project‘s Style Inventory (in build.js sites)
  - *`demo.vue`* - A file used to display documentation in Vue SPA and Gridsome-based sites

## Adding Components
- To move an existing component run `npm run component -- --mv` and select which component you would like to move from the list.
- To create a new component run `npm run component` and answer the questions when prompted.

## Styling Components
- Component all have a wrapper element with a class that is prefixed with `c_`.
- When styling a component, use BEM-like modifiers to add styles within the component.
  - For example, `<div class="c_text c_text--red"></div>` could make the color of text red.
- When adding or overriding component styles for a page layout or another component, create a new class and place your styles in the appropriate `.scss` file.
  - For example, styles for `<div class="home__header c_text"></div>` would go in `_css/pages/home.scss`.
  - In this case the CSS selector should be `.home__header` and not `.home .c_text`. Use the class, `.home`, to describe a page or a view when possible. 
- Styles for Vue components may go in either the `.vue` file or in the component‘s `.scss` file, depending on whether or not the CSS should be processed by SASS with the rest of the project‘s styles.