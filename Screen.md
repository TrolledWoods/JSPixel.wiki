# <a name="introduction">Introduction</a>
A screen is what allows PixelJS to draw on a canvas. It does a lot of things, and more are still to come! Anything that has to do with drawing directly to the screen, pixel by pixel, can be done here.

# <a name="sections">Sections</a>
* [`Introduction`](#introduction) Introduction to the page
* [`Sections`](#sections) Lists the pages in the documentation
* [`Constructors`](#constructors) Different ways to create a screen
* [`Methods`](#methods) Different ways of using the screen

# <a name="constructors">Constructors</a>
## Header
* [`FromID`](#FromID) Creates a screen from the id of a html canvas
* [`GetSection`](#GetSection) Returns a section of a screen
## <a name="FromID">FromID</a>
### Introduction
Creates a screen from the id of a html canvas

### Examples
```js
// Makes sure that everything is loaded before trying to access the Screen class
window.onload = function() {
   let screen = Screen.FromID({ id: 'my-html-canvas' }); // Create a screen from a canvas
   screen.Clear({ color: "black" }); // Clear the screen black
   screen.DrawRect({ x: 5, y: 5, width: 20, height: 20, color: "blue" }); // Draw a rectangle on the screen
};
```

## <a name="GetSection">GetSection</a>
### Introduction
Returns a portion of a screen that can be drawn to

### Parameters
* `x` The leftmost pixel that is going to be sectioned off
* `y` The upmost pixel that is going to be sectioned off
* `width` The width of the section
* `height` The height of the section

### Examples
```js
// Makes sure that everything is loaded before trying to access the Screen class
window.onload = function() {
   let screen = Screen.FromID({ id: 'my-html-canvas' }); // Create a screen from a canvas
   let section = screen.GetSection({ x: 10, y: 10, width: 50, height: 50 });
   screen.Clear({ color: "blue" }); // Clear the entire screen blue
   section.Clear({ color: "black" }); // Clear the section black. Note that the entire canvas isn't black
};
```

# <a name="methods">Methods</a>
## Header

## <a name="DrawRect">DrawRect</a>
### Introduction
Draws a rectangle on the screen

### Parameters
* `x` The x position of the rectangle
* `y` The y position of the rectangle
* `width` The width of the rectangle
* `height` The height of the rectangle
* `color`* The color of the rectangle, defaults to red

### Examples
```js
window.onload = function() {
   let screen = Screen.FromID({ id: 'my-html-canvas' }); // Create a screen from a canvas
    screen.Clear({ color: "black" });
    screen.DrawRect({ x: 5, y: 5, width: 20, height: 20, color: "green" });
}
```

## <a name="DrawLine">DrawLine</a>
### Introduction
Draws a line on the screen

### Parameters
* `x1` The x coordinate of the first point on the line
* `y1` The y coordinate of the first point on the line
* `x2` The x coordinate of the second point on the line
* `y2` The y coordinate of the second point on the line
* `color`* The color of the line, defaults to black

### Examples
```js
window.onload = function() {
   let screen = Screen.FromID({ id: 'my-html-canvas' }); // Create a screen from a canvas
   screen.DrawLine({ x1: 4, y1: 10, x2: 123, y2: 50, color: "red" }); 
}
```

## <a name="DrawCircle">DrawCircle</a>
### Introduction
Draws a rectangle on the screen

### Parameters
* `x` The x position of the circle
* `y` The y position of the circle
* `r` The radius of the circle 
* `color`* The color of the circle, defaults to red

### Examples
```js
window.onload = function() {
   let screen = Screen.FromID({ id: 'my-html-canvas' }); // Create a screen from a canvas
    screen.Clear({ color: "black" });
    screen.DrawCircle({ x: 50, y: 50, r: 20, color: "green" });
}
```

## <a name="DrawText">DrawText</a>
### Introduction
Draws some text on the screen

### Parameters
* `x` The x position of the text
* `y` The y position of the text
* `text` The text that will be drawn on the screen
* `font`* The font of the text, defaults to 12px Arial
* `color`* The color of the text, defaults to white

### Examples
```js
window.onload = function() {
   let screen = Screen.FromID({ id: 'my-html-canvas' }); // Create a screen from a canvas
    screen.Clear({ color: "black" });
    screen.DrawCircle(
         { x: 50, y: 50, 
           text: "Lorem ipsum",
           font: "Arial 25px", color: "green" });
}
```

## <a name="DrawGraphic">DrawGraphic</a>
### Introduction
Draws a texture, an animation or an animation controller on the screen

### Parameters
* `x`:`number` The x position of the graphic
* `y`:`number´ The y position of the graphic
* `width`:`number`* The width of the graphic, defaults to its own width
* `height`:`number`* The height of the graphic, defaults to its own height
* `graphic`:[`Texture`](Texture):[`Animation`](Animation):[`AnimationController`](AnimationController) The graphic that is going to be drawn on the screen

### Examples
```js
window.onload = function() {
   let screen = Screen.FromID({ id: 'my-html-canvas' }); // Create a screen from a canvas
   screen.Clear({ color: "black" });
   
   Texture.LoadTexture({ file: "ImgMeLike.png" })
       .then(texture => {
           screen.DrawGraphic({ x: 5, y: 5, width: 30, height: 30, graphic: texture });
       });
}
```
## <a name="DrawTexture">DrawTexture</a>
### Introduction
Draws a texture, an animation or an animation controller on the screen

### Parameters
* `x`:`number` The x position of the graphic
* `y`:`number´ The y position of the graphic
* `width`:`number`* The width of the graphic, defaults to its own width
* `height`:`number`* The height of the graphic, defaults to its own height
* `texture`:[`Texture`](Texture) The texture that is going to be drawn on the screen

### Examples
```js
window.onload = function() {
   let screen = Screen.FromID({ id: 'my-html-canvas' }); // Create a screen from a canvas
   screen.Clear({ color: "black" });
   
   Texture.LoadTexture({ file: "ImgMeLike.png" })
       .then(texture => {
           screen.DrawTexture({ x: 5, y: 5, width: 30, height: 30, texture: texture });
       });
}
```
## <a name="DrawAnimation">DrawAnimation</a>
### Introduction
Draws a texture, an animation or an animation controller on the screen

### Parameters
* `x`:`number` The x position of the graphic
* `y`:`number´ The y position of the graphic
* `width`:`number`* The width of the graphic, defaults to its own width
* `height`:`number`* The height of the graphic, defaults to its own height
* `animation`:[`Animation`](Animation) The animation that is going to be drawn on the screen

### Examples
```js
window.onload = function() {
   let screen = Screen.FromID({ id: 'my-html-canvas' }); // Create a screen from a canvas
   screen.Clear({ color: "black" });
   
   Texture.LoadTexture({ file: "animaton.png" })
       .then(texture => {
           let animation = Animation.FromTextureAtlas({
           texture: texture, frame_size: { x: 126, y: 126 }
           });
           screen.DrawAnimation({ x: 5, y: 5, width: 30, height: 30, texture: texture });
       });
}
```