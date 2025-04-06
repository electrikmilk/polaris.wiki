## Methods

A scene is provided a `renderer` which is an instance of `CanvasRenderer` which has the following methods:

| Method     | Description |
|:-----------|:------------------------------------------------ |
| `clearScreen()` | Renders a `clearRect()` to the entire canvas. |
| `saveCtx()`   | Saves the current canvas context. |
| `restoreCtx()`   | Restores the current canvas context. |
| `append(...canvasObj)`   | Append a canvas object to the rendering loop. |
| `toggleFullscreen()` | Toggle making the page full screen. |

## Animations

Animate all objects in the scene.

| Method     | Description |
|:-----------|:------------------------------------------------ |
| `fadeIn()` | Run the `fadeIn()` method on all objects in the scene. |
| `fadeOut()`   | Run the `fadeOut()` method on all objects in the scene. |