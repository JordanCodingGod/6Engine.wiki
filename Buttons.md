# Buttons:
## Rectangular buttons:
Rectangular buttons are initialized by providing an X position, a Y position, a Width value, a Height value, and a Color value or Image file; Color uses the RGB format, while the Image value can use any image format supported by Processing 3.x.

###Syntax
For buttons that use color:
```
RectButton foo = new RectButton(X, Y, W, H, color(R, G, B));
```

For buttons that use an image:
```
RectButton foo = new RectButton(X, Y, W, H, sampleImage);
```

To retrieve the coordinates or dimensions of a shape, use the following syntax:
```
foo.getX();
foo.getY();
foo.getW();
foo.getH();
```

### Additional Features:

Outlines on buttons (supported in 6Engine 1.0003E onwards):
```
rectButton1.setOutline(outline color, outline weight);
```

Text on buttons:
```
rectButton1.setText(text string, text size (in pixels), text color);
```
##Elliptical Buttons