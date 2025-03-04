You can render text to the screen using the `CanvasText` class.

```javascript
new Game('#game', 640, 480, {
    'first': new Scene((renderer) => {
        const text = new CanvasText("Hello, World!");

        renderer.append(text);
    })
})
```

## Setting Text

The current text to be rendered is the `text` property. To update the text, it is recommended to use the `setText()` method to ensure that the text is resized properly.

```javascript
const text = new CanvasText("Hello, World!");
text.setText('Actually, goodbye!'); // Sets `text` and resizes the object to fit the text.

// or for more established text set the text initially...
class MyText extends CanvasText {
    text = 'Hello!';
}
```

## Styling

The text styling follows the CSS font rules format.

- Set the [`font-family`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) using the `font` property.
- Set the [`font size`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size) using the `size` property.
- Set [`font-style`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-style) values in the `styles` array property to set if the text should be bold, italic, etc.