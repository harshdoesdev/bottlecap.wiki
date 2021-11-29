Currently the canvas.js module exports a single function called `createCanvas`

## createCanvas

**Params**
- width {number} - width of the canvas
- height {number} - height of the canvas
- background {string} - background style of the canvas, default none
- smoothing {boolean} - enable/disable image smoothing, default enabled

### Example
```javascript
const { cnv, ctx, clearCanvas } = createCanvas(500, 500, 'black', true);
```