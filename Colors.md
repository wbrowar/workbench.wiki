- Colors that are defined in `package.json`, in the `colors` object, will be generated as SASS variables.
  - For example, `"blue": "rgb(0, 0, 255)"` can be used in the following ways in SCSS files:
    - `$color_blue` will output `var(--color-blue)`
    - Using the `colora()` SASS function allows you to set an alpha value onto a color while maintaining keeping it's RGB value as a CSS Custom Property. For example, `colora(blue, .6)` will output `rgba(var(--color-blue-rgb), .6)`
    - Setting the color value using CSS Custom Properties can override a color for easier theming. For example:
```scss
  .parent {
    --color-blue: rgb(100, 100, 255);
    
    .child {
      color: $color_blue;
    }
  }
```

Will compute to the following in the browser:

```css
  .parent .child {
    color: rgb(100, 100, 255);
  }
```