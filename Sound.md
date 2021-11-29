## playSound()

**Params**
- gainNode
- arrayBuffer - sound to play
- time {number} - time to skip and play from
- loop {boolean} - loop the sound

### Example
```javascript
playSound(soundMixer, assets.sound.bgm, 0, true);
```

## setVolume()

**Params**
- gainNode
- volume {number} - 1 - full volume 0 - mute

### Example
```javascript
setVolume(soundMixer, .5);
```

## stopSound()

**Params**
- source - sound
- time {number} - time to wait

### Example
```javascript
const source = playSound(soundMixer, assets.sound.bgm, 0, true);
stopSound(source);
```