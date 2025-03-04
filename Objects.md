The base class of all objects, everything you can render to the screen is a `CanvasObject`, if not it extends a class that extends a `CanvasObject`.

## Hiding and invisibility

Set the `hidden` boolean to `true` to exclude the object from the scene.

Set the `invisible` property to `true` to simply not render the object.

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

## Positioning

You can position an object in an area of the screen automatically using the `position` property.

It takes a string with the two positions separated by a space.

#### Positions

`y x`

- y: top, center, bottom
- x: left, middle, right

**Default:** `top left`

## Subobjects

Objects have an object property called `subObjects`. This primarily allows you to control multiple objects from a base object. For instance, you can put text on top of a `CanvasBox` and update the text by having the `CanvasText` as a subobject.

Subobjects `x` and `y` properties are relative to their parent object.