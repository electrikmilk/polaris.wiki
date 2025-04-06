Polaris comes with built-in physics algorithms for detecting object collision.

## Shapes

Every object has a `shape` property for use in automatic collision detection. The default shape of an object is `rectangle` but can optionally be set to `circle` for curved collision detection with rectangles and other circles.

- `rectangle`
- `circle`

## Automatic collision detection

You can do this automatically using the `CanvasObject`'s `move()` method. This method will move the object automatically by incrementing its `x` or `y` property if the object is allowed to move in a direction by checking if it is colliding with any other solid objects.

For automatic collision, objects in a scene you would like to have collision detection must have the `solid` property set to `true`.

```javascript
Key.pressed(['up'], () => {
    object.move(renderer, 'up', 10);
});
```

## Manual collision detection

The `colliding()` method is agnostic to shape type and routes the calculation for you.

Check if two objects are colliding manually:

```javascript
class TownShop extends CanvasImage {
    width = 200;
    width = 200;

    constructor() {
        super('./assets/town_shop.png')
    }

    tick() {
        if (colliding(player, this)) {
           game.loadScene('shop');
        }
    }
}
```

## Base collision detection functions

If you know which shape types you are comparing, you can also use the base collision detection methods.

```javascript
boxCollision(
        {
            x: 250,
            y: 180,
            height: 100,
            width: 100
        },
        {
            x: 250,
            y: 180,
            height: 100,
            width: 100
        }
);

circleCollision(
        {
            x: 100,
            y: 100,
            radius: 80
        },
        {
            x: 200,
            y: 200,
            radius: 50
        }
);

circleBoxCollision(
        // Circle
        {
            x: 100,
            y: 100,
            radius: 80
        },
        // Box
        {
            x: 250,
            y: 180,
            height: 100,
            width: 100
        }
);
```