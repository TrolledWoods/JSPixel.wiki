# [Screen](Screen).Clear
## Description
Clears a [Screen](Screen) with a color

## Parameters
* `color` The color that the screen is going to become

## Example
```js
// Make a screen that draws to a canvas with the id 'canvas'
let screen = new Screen(document.getElementById('canvas'));

// Clear the screen with the color blue
screen.Clear("blue");
```