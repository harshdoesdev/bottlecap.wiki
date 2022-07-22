## getDirection
It returns a Vector 2D Object and the movement input from keyboard are mapped to this object.
### Example
```javascript
const direction = Bottlecap.Keyboard.getDirection();

player.position.x += direction.x * SPEED * dt;
player.position.y += direction.y * SPEED * dt;
```

## keyDown
Checks if a key is down
### Example
```javascript
if(Keyboard.keyDown(Keyboard.KEYS.SPACEBAR)) {
  player.jump();
}
```