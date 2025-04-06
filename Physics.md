Polaris comes with built-in physics algorithms for handling sprite collision.

You can do this automatically by moving sprites using the `CanvasObject.move()` method. This method will automatically check if the object is allowed to move in a direction by checking if it is colliding with any other solid objects. Both sprites must have `solid` set to `true`.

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