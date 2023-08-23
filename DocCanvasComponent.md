# CanvasComponent
<h4>Displays Graphics (Rectangles and such)</h4>
<hr>

### Example

```java
CanvasComponent canvas = new CanvasComponent(); //Create instance of Canvasomponent
canvas.setOnDraw(new CanvasComponent.DrawEvent() {
    @Override
    public void trigger(Graphics g) {
         //Draw your stuff here
    }});
```

## Available methods

<code>Public</code>
- getName() -> Returns "CanvasComponent"
- setOnDraw(DrawEvent: event) -> Fires when JPanel paints
  
<code>Private</code>
- drawable() -> Returns the internal JPanel
- init() -> Used inside Setup class
- nowVisible() -> Used inside Setup class
- onLeave() -> Used inside Setup class
- giveComponents(...) -> Used inside Setup class