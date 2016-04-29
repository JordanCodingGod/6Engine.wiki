# Features
## Buttons:
### Rectangular buttons:
Rectangular buttons are initialized by providing an X position, a Y position, a Width value, a Height value, and a Color value. Color uses RGB. You may also provide an image file if you wish:
```
//For buttons that use color:
RectButton rectButton1 = new RectButton(X, Y, W, H, color(R, G, B));
//For buttons that use an image:
RectButton rectButton2 = new RectButton(X, Y, W, H, sampleImage);
```

#### Additional Features:

Outlines on buttons (supported in 6Engine 1.0003E onwards):

```
rectButton1.setOutline(outline color, outline weight);
//Outline weight is measured in pixels.
```
Text on buttons:
```
rectButton1.setText(text string, text size (in pixels), text color);
//Use RGB for color: color(R, G, B)
```
