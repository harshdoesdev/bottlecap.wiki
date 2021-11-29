Camera is a simple implementation of a 2D Game Camera using the Canvas API.

**Params**
- ctx - CanvasRenderingContext2D
- x - x coord of camera
- y - y coord of camera
- dx
- dy

## Example
```javascript
const camera = new Camera(ctx);

camera.attach();

// draw stuff here

camera.detach();
```