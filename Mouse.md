## Effects

Objects have properties you can use to check the current state of the object relative to the mouse or set effects when the mouse interacts with the object.

| Property | Type | Description |
|:-------|:-----|:------------|
| `hovering` | `Boolean` | If the mouse is currently hovering over the object. |
| `clicked` | `Boolean` | If the object has been clicked. |
| `cursor` | `Boolean` | Set the cursor to switch to when the object is hovered. |
| `followMouse` | `Boolean` | Sync the position of the object with the mouse. |

## Events

Override an object class and these methods to trigger events based on mouse interaction.

**CAUTION:** Hover methods are run on very tick that the mouse is, or is not, hovering the object. This may also impact animations.

| Method | Description |
|:-------|:------------|
| `onHover(ctx, canvas)` | The mouse has hovered over the object. |
| `onHoverEnd(ctx, canvas)` | The mouse has stopped hovering over the object. |
| `onHovering(ctx, canvas)` | Called continuously while the mouse is hovering over the object. |
| `onClick(ctx, canvas)` | The user has clicked on the object.  |
| `onClickEnd(ctx, canvas)` | The user has released the left mouse button after clicking on the object. |
| `onClickOutside(ctx, canvas)` | The user has clicked off of the object. |

## Get Mouse Position

You can import the global `Mouse` object, which is a `CanvasMouse` object. It has `x` and `y` properties you can use to base something on the position of the mouse.