Polaris includes a keyboard abstraction.

## Key object

- `Key.up(keys = [], callback)`
- `Key.down(keys = [], callback)`
- `Key.pressed(keys = [], callback)`
- `Key.on(keys = [], state = '', callback)`

## Key Map

Multiplatform key name reference:

| Key | Description |
|:-----|-------------|
| meta | Command/Control |
| alt | Alt/Option |

Arrow keys:

| Key | Description |
|:-----|-------------|
| up | Up Arrow Key |
| left | Right Arrow Key |
| right | Left Arrow Key |
| bottom | Bottom Arrow Key |

## Example

```javascript
Key.up(['w'], () => {
    obj.move(renderer, 'up', 10);
});
Key.up(['a'], () => {
    obj.move(renderer, 'left', 10);
});
Key.up(['s'], () => {
    obj.move(renderer, 'right', 10);
});
Key.up(['d'], () => {
    obj.move(renderer, 'down', 10);
});
```