Include `lazy.js` into a JS document and create a new instance using `window.lazy = new Lazy(config)`.

```javascript
import Lazy from 'lazy';

const config = {
    animationFunctions: {
        'fadePageBgColor': fadePageBgColor,
    },
    container: '#page',
};

window.lazy = new Lazy(config);
```

## Lazy Loading
To use Lazy Loading for better loading performance, add the `data-lazy-load` attribute to an element. By itself, this will do nothing, but when combined with the optional attributes, below, different modifications will be made to the element.

| Attribute | Example Value | Description |
| --- | --- | --- |
| `data-src` | `/img/FPO.png` | Changes to the `src` attribute for `<video>`, `<audio>`, and `<img>` tags. |
| `data-srcset` | `/img/FPO.png 1x, /img/FPO@2x.png 2x` | Changes to the `srcset` tag uses in `<img>` tags. |
| `data-width` | `2048` | Setting both `data-width` and `data-height` on an element will add inline styles to the element that allow it to proportionately take up as much room as an image would in that space. This can be used for placeholder images styled in CSS. |
| `data-height` | `2048` |  |

## Lazy Animations
When used with no value, `data-lazy-animate` simply adds the class `c_animate--animated` to an element. In your CSS, a transition or CSS animation can fire when `c_animate--animated` is added.

You can also configure a function that can be fired when the element is scrolled into the viewport by setting the value of `data-lazy-animate` to a JSON object. The JSON object uses animations defined in `_source/_js/animation.js`—which can be edited as needed. Greensock can be used to animate the object, however, any Javascript code added to `animations.js` can be fired and arbitrary arguments may be passed into your code.

Because Greensock is a decent sized library, `animation.js` is only loaded when it is needed, reducing overhead when it is not required.

See the "Lazy Animations" section in the `animate` component for a full list of accepted JSON arguments.