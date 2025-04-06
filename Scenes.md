Scenes can be levels in your game, areas, new chapters in a visual novel, etc.

In Polaris, a `Game` class is made up of scenes. Each scene has a short name like `start-menu` or `level1`, `characters-apartment`, etc.

The scene then takes a handler function, which is provided to the scene's renderer, which is created when the game loads the scene.

```javascript
new Game('#game', 640, 480, {
    'start-menu': new Scene((renderer) => {
        // ...
    })
})
```

For larger scenes, you'll likely want to create a `scenes` directory of JavaScript files for each scene:

```javascript
// scenes/main-menu.js
export default new Scene((renderer) => {
    // ...
})
```

The [renderer](https://github.com/electrikmilk/polaris/wiki/Rendering) can then be used to add objects to the scene, using the `append()` method.

```javascript
export default new Scene((renderer) => {
    const text = new CanvasText("Hello, World!");

    renderer.append(text);
})
```