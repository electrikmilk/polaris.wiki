## Animation Classes

### Base Animation Class

```javascript
new Animation(frames = [], msPerFrame = 1, times = 0)
```

### Object Animation Class

Animations with an object reference:

```javascript
new ObjectAnimation(object, frames = [], msPerFrame = 1, times = 0)
```

In both classes, `frames` are an array of functions which animate something.

## Methods

| Method     | Description |
|:-----------|:------------------------------------------------ |
| `start()` | Start the animation. Returns a promise to wait for the animation to finish. |
| `stop()`   | Stop the animation. |
| `onEnd()`   | Override to do something when the animation finishes. |

## Standard Animations

These standard animation methods are on all objects. They are also on the scene renderer to fade in or out, all objects in a scene.

- `fadeIn()`
- `fadeOut()`

On objects only:

- `toggleFade()`