The Docs for a Vue-based site live at `dev/docs/`. Every component in `_source/_components/` that contains a `demo.vue` will create a page in the docs.

Docs pages will always contain the navigation at the top. The rest of the content is created in Vue so the order and information shown is determined by the component maintainer.

There are some helper components that can be used to enhance the docs:

| Name | Description |
| --- | --- |
| `CodeExample` | Display the output of a component and show the code used. |
| `CssModifiers` | A table of CSS modifiers tied to the component’s root class. |
| `ImportPath` | The path used to import the component into another Javascript file. Clicking on this component will copy the import statement to the clipboard. |
| `PropsTable` | A table of props that can be passed into the Vue component. |