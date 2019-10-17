Include `scrollto.js` into a JS document and call the default, `scrollto()` function to init.

```javascript
import scrollto from 'scrollto';

function scrollToElement(el) {
    const elRect = el.getBoundingClientRect();
    const newY = elRect.top + document.body.scrollTop - 130;

    scrollto({ destination: newY });
}

const el = document.getElementById("section_1");
scrollToElement(el);
```

| Attribute | Default | Description |
| --- | --- | --- |
| `destination` | 0 | A `scrollTop` position, based on the top of the document. Leave this at `0` to go back to the top of the document. |
| `duration` | 500 | How long the animation shold take. |
| `easing` | 'easeOutQuad' | Easing function used to determine how the animation will look. Look into the `scroll.js` file to see what options are available. |
| `callback` | *undefined* | Pass in a callback function that should fire after animation is done. |