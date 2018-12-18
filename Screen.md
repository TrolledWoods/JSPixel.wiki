# Introduction
A screen is what allows PixelJS to draw on a canvas. It does a lot of things, and more are still to come! Anything that has to do with drawing directly to the screen, pixel by pixel, can be done here.

# Constructors
## FromID
### Introduction
Creates a screen from the id of a html canvas

### Examples
```js
// Makes sure that everything is loaded before trying to access the Screen class
window.onload = function() {
   let screen = Screen.FromID('my-html-canvas'); // Create a screen from a canvas
   screen.Clear({ color: "black" }); // Clear the screen black
   screen.DrawRect({ x: 5, y: 5, width: 20, height: 20 }); // Draw a rectangle on the screen
};
```

## GetSection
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
   let screen = Screen.FromID('my-html-canvas'); // Create a screen from a canvas
   let section = screen.GetSection({ x: 10, y: 10, width: 50, height: 50 });
   screen.Clear("blue"); // Clear the entire screen blue
   section.Clear("black"); // Clear the section black. Note that the entire canvas isn't black
};
```

# Methods
## DrawRect
### Introduction
Draws a rectangle on the screen