## Next Frame/Tick

Wait for the next tick. This can give the microtime needed to ensure all values and states have been applied before proceeding to the next instruction. Useful for animation or reactivity.

```javascript
await nextFrame();
```

## Sleep

Sleep for `ms` milliseconds.

```javascript
await sleep(ms);
```

## Is Empty

Check if a value is truly empty.

| Empty  |  Not Empty |
| ------ | ---------- |
| `{}`, `[]`, `null`, `undefined`, `typeof 'undefined'` `""` | `false`, `0` |

```javascript
if(empty(value)) {
    //
}
```

## Random Number

```javascript
randomInt(min, max);
```