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
// Create a screen from a canvas element
let screen = new Screen(document.getElementById('canvas'));

// Clears the screen with a red color
screen.Clear("red");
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

### Examples
```js
// Create a screen from a canvas element
let screen = new Screen(document.getElementById('canvas'));

// Load and draw the texture
LoadTexture('potato.png')
   .then(texture => {
       screen.DrawGraphic(texture, 40, 40);
   }
```
```js
// Create a screen from a canvas element
let screen = new Screen(document.getElementById('canvas'));
let animation;

// Create an animation
LoadTextures(['potato1.png', 'potato2.png', 'potato3.png'])
    .then(textures => {
        animation = new Animation(textures, 3);

        // Kickstart the main loop
        frame();
});

// Main loop
function frame() {
    window.requestAnimationFrame(frame);

    // Draw graphics to the screen
    screen.Clear("white");
    screen.DrawGraphic(animation, 0, 0);
}
```

## <a name="draw_texture">DrawTexture</a>
### Description
A more performant version of [`DrawGraphic`](#draw_graphic) that only supports textures and where width and height aren't optional

### Parameters
* `texture` The texture that will be drawn
* `x` How far from the left side of the screen the graphic will be drawn
* `y` How far from the top of the screen the graphic will be drawn
* `width` How wide the drawn graphic will be
* `height` How tall the drawn graphic will be

### Example
```js
// Create a screen from a canvas element
let screen = new Screen(document.getElementById('canvas'));

// Load and draw the texture
LoadTexture('potato.png')
   .then(texture => {
       screen.DrawTexture(texture, 40, 40, texture.width, texture.height);
   }
```

## <a name="draw_animation">DrawAnimation</a>
### Description
A more performant version of [`DrawGraphic`](#draw_graphic) that only supports animations and where width and height aren't optional

### Parameters
* `texture` The texture that will be drawn
* `x` How far from the left side of the screen the animation will be drawn
* `y` How far from the top of the screen the animation will be drawn
* `width` How wide the animation will be
* `height` How tall the animation will be

### Example
```js
// Create a screen from a canvas element
let screen = new Screen(document.getElementById('canvas'));
let animation;

// Create an animation
LoadTextures(['potato1.png', 'potato2.png', 'potato3.png'])
    .then(textures => {
        animation = new Animation(textures, 3);

        // Kickstart the main loop
        frame();
});

// Main loop
function frame() {
    window.requestAnimationFrame(frame);

    // Draw graphics to the screen
    screen.Clear("white");
    screen.DrawGraphic(animation, 0, 0);
}
```

## <a name="fill_rect">FillRect</a>
### Description
Fills a rectangle with a certain color

### Parameters
* `x` How far from the left side of the screen the rectangle will be drawn
* `y` How far from the top of the screen the rectangle will be drawn
* `width` How wide the rectangle will be
* `height` How tall the rectangle will be
* `color` What color the rectangle will be

### Example
```js
// Create a screen from a canvas element
let screen = new Screen(document.getElementById('canvas'));

// Draw a blue rectangle
screen.DrawRect(10, 10, 50, 50, "blue");
```

## <a name="fill_circle">FillCircle</a>
### Parameters
* `x` How far from the left side of the screen the circle will be drawn
* `y` How far from the top of the screen the circle will be drawn
* `radius` What radius the circle will have
* `color` What color the circle will be

### Example
```js
// Create a screen from a canvas element
let screen = new Screen(document.getElementById('canvas'));

// Draw a cyan circle
screen.DrawRect(50, 50, 30, "cyan");
```

## <a name="draw_line">DrawLine</a>
Draws a line from (x1, y1) to (x2, y2) with the specified color
```js
screen.DrawLine(x1, y1, x2, y2, color);
```

## <a name="set_target">SetTarget</a>
### Description
Sets the rendering target for the screen. The rendering target can be either an html `canvas` or a [`Texture`](Texture)

### Parameters
* `target` The target that the [`Screen`](Screen) is going to draw on

### Examples
```js
// Create a screen without a canvas to draw on
let screen = new Screen(null);

// Set the target now
screen.SetTarget(document.getElementById("canvas"));

// Draw some stuff to make sure that the screen draws to the canvas now
screen.DrawRect(0, 0, 40, 40, "blue");
screen.DrawRect(50, 20, 10, 60, "red");
```

## <a name="set_target_texture">SetTargetTexture</a>
### Description
A more performant version of [`SetTarget`](#set_target) that only accepts a texture

### Parameters
* `texture` The texture that the screen will draw on

### Examples
```js
// Load a texture
LoadTexture('potato.png')
   .then(texture => {
       // Make a screen that draws on a canvas
       let canvas = document.getElementById('canvas');
       let screen = new Screen(canvas);

       // Draw some stuff on the texture 
       canvas.SetTargetTexture(texture);
       canvas.DrawRect(0, 0, 20, 20, "black");

       // Draw the texture on the canvas to make sure that 
       // we drew a black rectangle on the texture
       canvas.SetTargetCanvas(canvas);
       canvas.DrawGraphic(texture, 0, 0);
   });
```

## <a name="set_target_canvas">SetTargetCanvas</a>
### Description
A more performant version of [`SetTarget`](#set_target) that only accepts a canvas

### Parameters
* `canvas` The canvas that the screen will draw on

### Examples
```js
// Load a texture
LoadTexture('potato.png')
   .then(texture => {
       // Make a screen that draws on a canvas
       let canvas = document.getElementById('canvas');
       let screen = new Screen(canvas);

       // Draw some stuff on the texture 
       canvas.SetTargetTexture(texture);
       canvas.DrawRect(0, 0, 20, 20, "black");

       // Draw the texture on the canvas to make sure that 
       // we drew a black rectangle on the texture
       canvas.SetTargetCanvas(canvas);
       canvas.DrawGraphic(texture, 0, 0);
   });
```