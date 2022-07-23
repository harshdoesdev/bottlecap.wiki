## play()

**Params**
- gainNode
- arrayBuffer - sound to play
- time {number} - time to skip and play from
- loop {boolean} - loop the sound

### Example
```javascript
Bottlecap.Sound.play(soundMixer, assets.sound.bgm, 0, true);
```

## setVolume()

**Params**
- gainNode
- volume {number} - 1 - full volume 0 - mute

### Example
```javascript
Bottlecap.Sound.setVolume(soundMixer, .5);
```

## stop()

**Params**
- source - sound
- time {number} - time to wait

### Example
```javascript
const source = Bottlecap.Sound.play(soundMixer, assets.sound.bgm, 0, true);
Bottlecap.Sound.stop(source);
```