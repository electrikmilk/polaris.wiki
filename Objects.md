The base class of all objects, everything you can render to the screen is a `CanvasObject`, if not it extends a class that extends a `CanvasObject`.

## Ordering

Every object has an `order` property. This is used to sort objects by this property to ensure they are rendered in the proper order.

## Visibility

Set the `hidden` boolean to `true` to exclude the object from the scene.

Set the `invisible` property to `true` to simply not render the object.

You can also use the `opacity` property to partially or completely hide an object, but still technically render it.

## Flashing

Flash an object on the screen. It toggles the object boolean property `invisible`. `ms` is how long between toggling invisibility.

```javascript
object.flash(ms = 100, times = 0);
```

Note that `times` is `0` by default, this means there are no times to check if we've reached, so it just flashes indefinitely.

This is nice for some objects, but you eventually might want to stop flashing.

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

- y: top, center, bottom
- x: left, middle, right

**Default:** `top left`

### Size

An object's size can be set using the `width` and `height` properties. You can also use the `scale` property, to simply make the object larger or smaller that can easily be reset without needing to adjust the width and height.

However, there are the methods `scaleUp(increment = 10)` and `scaleDown(decrement = 10)` to scale up and down the `width` and `height` of the object.

### Rotation

An object can be easily rotated by setting the `angle` property.

## Margin

Objects have a `margin` property for spacing the object from the corners of the screen.

The methods `safeAreaTop()`, `safeAreaLeft(canvas), `safeAreaRight(canvas), `safeAreaBottom(canvas)` all use this property to help position the object within the margin by using them to set `x`, `y`, `width`, `height`, etc. relative to the size of the screen.

```javascript
this.x = this.safeAreaLeft()
```

The methods `marginWidth(canvas)` and `marginHeight(canvas)` provide the width or height that will fit the object within the `margin` property relative to the width or height of the screen.

```javascript
this.width = this.marginWidth()
this.height = this.marginHeight()
```

## Subobjects

Objects have an object property called `subObjects`. This primarily allows you to control multiple objects from a base object. For instance, you can put text on top of a `CanvasBox` and update the text by having the `CanvasText` as a subobject.

Subobjects `x` and `y` properties are relative to their parent object.