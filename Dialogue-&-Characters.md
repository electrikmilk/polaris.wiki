Polaris includes a default `Character` class and a fully functional dialogue box.

## Dialogue Box

Create a dialogue box:

```javascript
const dialogueBox = new CanvasDialogueBox(dialogue, x = 10, y = 10, width = 500, height = 100);
```

`x`, `y`, `width`, and `height` are set automatically to position the box at the top of the screen.

<img width="635" alt="Dialogue Box Example" src="https://github.com/user-attachments/assets/45b23fc8-ef6a-45a9-8636-0a427a1f244f" />

The dialogue box includes a built-in typewriter text animation effect.

A flashing indicator is shown when there is more dialogue to read.

The dialogue advances when the spacebar is pressed.

## Characters

Create a character by extending the `Character` class:

```javascript
// characters/CoolGuy.js
export default class CoolGuy extends Character {
    name = 'Cool Guy';
    image = '/assets/characters/coolguy.jpg';
    images = {HappyExpression: '/assets/characters/coolguy_happy.jpg'};
}
```

Set dialogue with a character:

```javascript
{char: CoolGuy, text: ""}
```

### Image

The image is a `CanvasImage` subobject of the `CanvasDialogueBox`. Its position is set to be the end of the box. The dialogue text will wrap around to avoid overlaying the image.

Set a custom image:

```javascript
{char: CoolGuy, text: "", image: '/assets/some-image.jpg'}
```

Or an expression you set on the characters:

```javascript
{char: CoolGuy, text: "", image: CoolGuy.images.HappyExpression}
```

<img width="634" alt="Screenshot 2025-04-06 at 15 34 47" src="https://github.com/user-attachments/assets/12c7ee25-8466-4c83-b428-4323dd78f5ad" />

## Dialogue Format

For basic dialogue, informing the player of something can be done with a simple array:

```javascript
new CanvasDialogueBox(['line 1','line 2'])
```

### Dialogue Object

| Property     | Description |
|:-----------|:------------------------------------------------ |
| `char` | A `Character` object. Optional: If `image` property is set, it will be used if no `image` property is set on the dialogue object.  |
| `image`   | Optional path to image to show during dialogue, overrides any `Character` image. |
| `text`   | Dialogue text to display. |
| `onEnd()` | Method that will be called when the dialogue has finished animating. |

```javascript
new CanvasDialogueBox([
  {char: Character, image: 'path/to/image.jpg', text: 'Test', onEnd: () => {}}
])
```

They can also be mixed in the same array!

```javascript
new CanvasDialogueBox([
    {char: CoolGuy, text: 'Anyways, smell ya later'},
    '* Cool Guy leaves in the most cool and epic way you\'ve personally ever seen. You watch in awe.'
])
```