# Constructors
A screen allows you to draw things to a Texture or a Canvas.
The constructor of a screen simply requires a Texture or a Canvas.
```js
let draw_to_canvas = new Canvas(canvas);
let draw_to_texture = new Canvas(texture);
```

# Methods
* [`Clear(r, g, b)`](#clear) | Clears the screen with the specified color
* [`DrawGraphic(graphic, x, y, width*, height*)`](#draw_graphic) | Draws a texture or an animation in the specified location
* [`DrawTexture(texture, x, y, width, height)`](#draw_texture) | Draws a texture(not an animation) in the specified location. This is more performant than `DrawTexture`
* [`DrawAnimation(animation, x, y, width, height)`](#draw_animation) | Draws an animation(not a texture) in the specified location. This is more performant than `DrawTexture`
* [`FillRect(x, y, width, height, color)`](#fill_rect) | Fills a rectangle with the specified color and in the specified location
* [`FillCircle(x, y, r, color)`](#fill_circle) | Fills a circle at the specified location and with the specified radius
* [`DrawLine(x1, y1, x2, y2, color)`](#draw_line) | Draws a line with the specified color
* [`SetTarget(target)`](#set_target) | Sets the screens drawing target to the `target`. The target can be either a canvas or a texture
* [`SetTargetTexture(target)`](#set_target_texture) | Sets the screens drawing target to the `target`. The target must be a texture. This is more performant than [`SetTarget`](#set_target) 
* [`SetTargetCanvas(target)`](#set_target_canvas) | Sets the screens drawing target to the `target`. The target must be a canvas. This is more performant than [`SetTarget`](#set_target) 

\* optional argument

# Drawing with a Screen
## <a name="clear">Clear</a>
### Description
Clears the entire Screen with the specified color

### Parameters
* `color` The color that the [Screen](Screen) is going to be cleared as

### Example
```js
// Make a new screen that draws on a canvas(Where to get that canvas is your job to figure out)
let screen = new Screen(canvas);

// Clears the screen with a red color
screen.Clear(RGB(255, 0, 0));
```

## <a name="draw_graphic">DrawGraphic</a>
### Description
Draws a texture or an animation on the screen

### Parameters
* `graphic` The texture or the animation to draw
* `x` How far from the left side of the screen the graphic should be drawn
* `y` How far from the top of the screen the graphic should be drawn
* \*`width` How wide the drawn graphic should be. Defaults to the width of the texture.               `Optional`
* \*`height` How high the drawn graphic should be. Defaults to the height of the texture.             `Optional`

### Example
```js
// Make a screen
let screen = new Screen(document.getElementById('canvas'));

// Load a texture
LoadTexture('potato.png')
   .then(texture => {
       // Draw the texture
       screen.DrawGraphic(texture, 40, 40);
   }
```
```js
// Make a screen
let screen = new Screen(document.getElementById('canvas'));

// Prepare a variable that will hold the animation
let animation;

// Load some textures to put in an animation
LoadTextures(['potato1.png', 'potato2.png', 'potato3.png'])
    .then(textures => {
        // Make an animation
        animation = new Animation(textures, 3);

        // Start the loop that will run every frame, drawing the animation
        frame();
});

function frame() {
    // Make sure that the frame function runs every frame
    window.requestAnimationFrame(frame);

    // Clear the screen
    screen.Clear("white");

    // Draw the animation
    screen.DrawGraphic(animation, 0, 0);
}
```

## <a name="draw_texture">DrawTexture</a>
### Description
A more performant version of [`DrawGraphic`](#draw_graphic) that only supports textures and where width and height aren't optional

### Parameters
* `texture` The texture that will be drawn
* `x` How far from the left side of the screen the graphic should be drawn
* `y` How far from the top of the screen the graphic should be drawn
* `width` How wide the drawn graphic should be
* `height` How high the drawn graphic should be

### Example
```js
// Make a screen
let screen = new Screen(document.getElementById('canvas'));

// Load a texture
LoadTexture('potato.png')
  .then(texture => {
     // Draw the texture
     screen.DrawGraphic(texture, 40, 40, texture.width, texture.height);
  }
```

## <a name="draw_animation">DrawAnimation</a>
A more performant version of [`DrawGraphic`](#draw_graphic) that only supports animations
and where width and height aren't optional
```js
screen.DrawAnimation(animation, x, y, width, height);
```

## <a name="fill_rect">FillRect</a>
Fills a rectangle at the specified location, with the specified width and height and with the specified color.
```js
screen.FillRect(x, y, width, height, color);
```

## <a name="fill_circle">FillCircle</a>
Fills a rectangle at the specified location, with the specified radius and with the specified color.
```js
screen.FillCircle(x, y, r, color);
```

## <a name="draw_line">DrawLine</a>
Draws a line from (x1, y1) to (x2, y2) with the specified color
```js
screen.DrawLine(x1, y1, x2, y2, color);
```

## <a name="set_target">SetTarget</a>
Sets the rendering target for the screen. The rendering target can be either an html `canvas` or a [`Texture`](Texture)
```js
screen.SetTarget(target);
```

## <a name="set_target_texture">SetTargetTexture</a>
A more performant version of [`SetTarget`](#set_target) that only allows a [`Texture`](Texture) as a target.
```js
screen.SetTargetTexture(target);
```

## <a name="set_target_canvas">SetTargetCanvas</a>
A more performant version of [`SetTarget`](#set_target) that only allows a `canvas` as a target.
```js
screen.SetTargetCanvas(target);
```