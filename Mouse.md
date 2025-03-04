## Object mouse events and effects

Objects have properties you can use to check the current state of the object relative to the mouse or set effects when the mouse interacts with the object.

- `hovering: Boolean` - if the mouse is currently hovering the object.
- `clicked: Boolean` - if the object has been clicked.
- `cursor: Boolean` - Set the cursor to switch to when the object is hovered.
- `followMouse: Boolean` - Sync the position of the object with the mouse.

Override an object class and these methods to trigger events based on mouse interaction.

- `onHover(ctx, canvas)` - The mouse has hovered over the object.
- `onHoverEnd(ctx, canvas)` - The mouse has stopped hovering over the object.
- `onHovering(ctx, canvas)` - Called continuously while the mouse is hovering the object.
- `onClick(ctx, canvas)` - The user has clicked on the object. 
- `onClickEnd(ctx, canvas)` - The user has released the left mouse button after clicking on the object.
- `onClickOutside(ctx, canvas)` - The user has clicked off of the object.