This module provides 3 functions `loadImage`, `loadSound` and `loadJSON` which can be used for loading images, sounds and json files asynchronously. They return a Promise which is resolved once the asset has been loaded, else rejects.

## Loader
A Basic, Reusable Asset Loader
### Example
```javascript
import Loader from './bottlecap/loader.js';

const loader = new Loader();

loader
  .addImage('spritesheet', './res/spritesheet.png')
  .addSound('bgm', './res/bgm.mp3')
  .addJSON('data', './res/data.json')
  .load(onComplete, onError);

const onComplete = loadedAssets => {
 // pass loaded assets to asset manager
};

const onError = e => {
  // handle error
};

// render function
render() {
 if(loader.loading) {
   drawLoadingScreen();
   return;
 }

 // do stuff
}

```

## loadImage

**Params**
- name - name of image
- src - path/url of image

### Example
```javascript
import { loadImage } from './bottlecap/loader.js';

const { value } = await loadImage('spritesheet', './resources/spritesheet.png');
```

## loadSound

**Params**
- name - name of sound
- src - path/url of sound

### Example
```javascript
import { loadSound } from './bottlecap/loader.js';

const { value } = await loadSound('bgm', './resources/bgm.mp3');
```

## loadJSON

**Params**
- name - name of json file
- src - path/url of json file

### Example
```javascript
import { loadJSON } from './bottlecap/loader.js';

const { value } = await loadJSON('level1', './resources/level1.json');
```

## Loading Multiple Assets at Once
You can load multiple asset once in following manner
```javascript
import { loadImage, loadJSON, loadSound } from './bottlecap/loader.js';

const start = () => {

  const assets = {
    image: {},
    sound: {},
    json: {}
  };

  const loadPromises = [
    loadImage('spritesheet', './spritesheet.png'), 
    loadSound('bgm', './bgm.mp3'), 
    loadSound('shoot', './shoot.wav'), 
    loadJSON('lvl1', './level1.json')
  ];

  Promise.all(loadPromises).then(loadedAssets => {
    loadedAssets.forEach(({ name, value, type }) => {
      assets[type][name] = value;
    });
  }).catch(console.error);

};

start();
```

