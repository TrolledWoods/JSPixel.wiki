# Constructors
A screen allows you to draw things to a Texture or a Canvas.
The constructor of a screen simply requires a Texture or a Canvas.
```js
let draw_to_canvas = new Canvas(canvas);
let draw_to_texture = new Canvas(texture);
```

# Methods
* [`Clear(r, g, b)`](#clear) | Clears the screen with the specified color
* [`DrawTexture(x, y, width*, height*)`](#draw_texture) | Draws a texture or an animation in the specified location
* [`DrawTextureUnsafe(x, y, width, height)`](#draw_texture_unsafe) | Draws a texture(not an animation) in the specified location. This is more performant then `DrawTexture`

\* optional argument

# Drawing with a Screen
## <a name="clear">Clear</a>
Clears the entire Screen with the specified color
```js
// Make a new screen that draws on a canvas(Where to get that canvas is your job to figure out)
let screen = new Screen(canvas);

// Clears the screen with a red color
screen.Clear(255, 0, 0);
```

## <a name="draw_texture">DrawTexture</a>
Draws a texture or an animation on the screen
```js
screen.DrawTexture(texture, x, y, width*, height*);
```
\* optional argument

## <a name="draw_texture_unsafe">DrawTextureUnsafe</a>
DrawTexture has a more performant version that only supports textures
and where width and height aren't optional
```js
screen.DrawTextureUnsafe(texture, x, y, width, height);
```