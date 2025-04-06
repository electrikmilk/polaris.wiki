Polaris comes with built-in physics algorithms for detecting object collision.

## Automatic collision detection

You can do this automatically using the `CanvasObject`'s `move()` method. This method will move the object automatically by incrementing its `x` or `y` property if the object is allowed to move in a direction by checking if it is colliding with any other solid objects.

For automatic collision, objects in a scene you would like to have collision detection must have the `solid` property set to `true`.

```javascript
Key.pressed(['up'], () => {
    object.move(renderer, 'up', 10);
});
```

Check if two objects are colliding manually or do some custom collision:

```javascript
const object1 = new CanvasObject({
    solid: true
})
const object2 = new CanvasObject({
    shape: 'circle',
    solid: true
})

colliding(object1, object2)
```

## Manual collision checking

```
// Custom collision detection
boxCollision(
        {
            x: 250,
            y: 180
        },
        {
            x: 250,
            y: 180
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
)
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
)
```



```

```