The base class of all objects, everything you can render to the screen is a `CanvasObject`, if not it extends a class that extends a `CanvasObject`.

## Rendering

If you want to render something custom, extend the `CanvasObject` class.

By default, a `CanvasObject` renders nothing. This is because it only has a placeholder `render()` method. This is the method that is run by the `CanvasRenderer`, requesting it to render the object using the canvas context.

Override this method in your own `CanvasObject` class to render something to the canvas.

```javascript
class MyCanvasObject extends CanvasObject {
    render(ctx, canvas) {
        ctx.beginPath();
        // ...
    }
}
```

### Initialization

When objects are added to a canvas renderer, it calls a method if it exists on the object called `init()`. Override this method in your object to initialize something about your object, for instance, if you need to size it using the canvas or canvas context.

```javascript
class MyCanvasObject extends CanvasObject {
    init(canvas, ctx) {
        this.width = canvas.width / 2;
    }
}
```

## Ordering

Every object has an `order` property. This is used to sort objects by this property to ensure they are rendered in the proper order.

## Visibility

### Properties

| Property | Type | Description |
|:---------|:-----|:------------|
| `hidden` | `Boolean` | Excludes the object entirely when rendering the scene. No object functions are run during the render. |
| `invisible` | `Boolean` | <ul><li>Prevents the object's `render()` function from being called.</li><li>The debug display will still be shown.</li><li>The `tick()` and `init()` functions will still be run.</li></ul> |
| `opacity` | `Number` | Partially or entirely hide an object, but still render it. |

### Methods

| Method     | Description |
|:-----------|:------------------------------------------------ |
| `toggle()` | If the object is hidden, show it or vice versa. |
| `show()`   | Show the object. |
| `hide()`   | Hide the object. |

### Flashing

Flash an object on the screen. It toggles the object's boolean property `invisible`. `ms` is how long between toggling invisibility.

```javascript
object.flash(ms = 100, times = 0);
```

Note that `times` is `0` by default; this means there are no times to check if we've reached, so it just flashes indefinitely.

To stop the object flashing manually, use the `stopFlashing()` method.

```javascript
object.stopFlashing();
```

## Positioning, Sizing & Rotation

### Position

Objects can be in fixed positions using the `x` and `y` properties.

You also can position an object in an area of the screen automatically using the `position` property.

It takes a string with the two positions separated by a space.

#### Positions

`y x`

- **y:** top, center, bottom
- **x:** left, middle, right

**Default:** `top left`

### Size

An object's size can be set using the `width` and `height` properties. You can also use the `scale` property to simply make the object larger or smaller, which can easily be reset without needing to adjust the width and height.

However, there are the methods `scaleUp(increment = 10)` and `scaleDown(decrement = 10)` to scale up and down the `width` and `height` of the object.

### Rotation

An object can be rotated by setting the `angle` property.

## Margin

Objects have a `margin` property for spacing the object from the corners of the screen.

The methods `safeAreaTop()`, `safeAreaLeft(canvas)`, `safeAreaRight(canvas)`, `safeAreaBottom(canvas)` all use this property to help position the object within the margin by using them to set `x`, `y`, `width`, `height`, etc. relative to the size of the screen.

```javascript
this.x = this.safeAreaLeft()
```

The methods `marginWidth(canvas)` and `marginHeight(canvas)` provide the width or height that will fit the object within the `margin` property relative to the width or height of the screen.

```javascript
this.width = this.marginWidth()
this.height = this.marginHeight()
```

## Styling

### Properties

| Property | Type | Description |
|:---------|:-----|:------------|
| `fill` | `String` | The color of the fill of the object. |
| `stroke` | `String` | The color of the object's border. |
| `strokeWidth` | `Number` | The width of the object's border. |
| `shadow` | `CanvasShadow` | Create a `CanvasShadow` object. |
| `gradient` | `CanvasGradient` | Create a `CanvasGradient` object. |

### Shadow

```javascript
new CanvasShadow(color, blur = 0, offsetX = 0, offsetY = 0);
```

### Gradient

```javascript
new CanvasGradient(colors, type = 'linear', ratio = 0, angle = 0);
```

The types are 'linear' and 'radial'.

## Subobjects

Objects have an object property called `subObjects`. This primarily allows you to control multiple objects from a base object. For instance, you can put text on top of a `CanvasBox` and update the text by having the `CanvasText` as a subobject.

Subobjects `x`, `y`, and `angle` properties are relative to their parent object.

## Debug

Set the `debug` property to `true` on an object to have it render debug information around your object.

- Visibility
- Hovering
- X & Y
- Width & Height

It picks a random color to highlight the object and to color the debug panel.

<img width="354" alt="Screenshot 2025-04-06 at 16 39 55" src="https://github.com/user-attachments/assets/e4ac1d46-5a09-41be-8418-53f4d7e1db9e" />
