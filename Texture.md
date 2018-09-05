# Constructors
## Summary
* [`Constructor`](#from_image) Creates a texture from an image
* [`LoadTexture`](#load_from_url) Loads a texture from a url
* [`LoadTextures`](#load_several) Loads several textures in parallel

## <a name="from_image">Constructor</a>
### Description
Creates a new texture from an area of an image

### Parameters
* `image` The image that the texture will be taken from
* `crop_x` The x coordinate of the area
* `crop_y` The y coordinate of the area
* `crop_width` The width of the area
* `crop_height` The height of the area

### Example
```js
// Load a texture from an area of an image 
let image = document.getElementById('potato');
let texture = new Texture(image, 10, 20, image.width - 40, image.height - 100);

// Draw the texture to a screen
let screen = new Screen(document.getElementById('canvas'));
screen.DrawGraphic(texture, 0, 0);
```

## <a name="load_from_url">LoadTexture</a>
### Description
Returns a promise that resolves with a texture from a url

### Parameters
* `path` The source of the texture
* `resolve` The texture that was loaded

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

## <a name='load_several'>LoadTextures</a>
### Description
Loads several textures in parallel

### Parameters
* `paths` Can be either an array of paths or a dictionary of paths
* `resolve` If `paths` is an array the function resolves with an array of textures in the same order as the paths. If `paths` is a dictionary, resolves in a dictionary where the values are replaced with corresponding textures and the keys stay the same.

### Examples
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
```js
// Create a screen from a canvas element
let screen = new Screen(document.getElementById('canvas'));

// Load a dictionary of textures
LoadTextures({ "potato": "potato.png", "fish": "fish.png", "food": "foods.png" })
    .then(textures => {
        screen.Clear("blue");
        screen.DrawGraphic(textures["potato"], 0, 0);
        screen.DrawGraphic(textures["food"], 60, 40);
});
```

# Methods
## Summary
* [`GetArea(x, y, width, height)`](#get_area) Returns a new [`Texture`](Texture) that is an area of this [`Texture`](Texture)
* [`GetAreas(positions, width, height)`](#get_areas) Returns an array of textures that are sections of this [`Texture`](Texture)
* [`SplitIntoGrid(off_x, off_y, tile_off_x, tile_off_y, tile_width, tile_height, *grid_width, *grid_height)`](#split_into_grid) Returns an array of textures that are sections of this [`Texture`](Texture). The sections are ordered in a grid

## <a name="get_area">GetArea</a>
### Description
Returns a new [`Texture`](Texture) that is an area of the current texture.

### Parameters
* `x` The x coordinate of the area
* `y` The y coordinate of the area
* `width` The width of the area
* `height` The height of the area
* `return` A [`Texture`](Texture) that is an area of this [`Texture`](Texture)

### Example

## <a name="get_areas">GetAreas</a>
### Description
Returns an array of textures that area all part of this [`Texture`](Texture)

### Parameters
* `positions` An array that has two elements for each area, one for x and one for y. `[x0, y0, x1, y1, x2, y2]`
* `width` The width of each area
* `height` The height of each area
* `returns` An array of textures that are areas of this [`Texture`](Texture)

### Example

## <a name="split_into_grid">SplitIntoGrid</a>
### Description
Returns an array of textures that are part of this area, ordered in a grid

### Parameters
off_x, off_y, tile_off_x, tile_off_y, tile_width, tile_height
* `off_x` The x coordinate of the grids upper left corner
* `off_y` The y coordinate of the grids upper left corner
* `tile_off_x` The horizontal distance between each tile
* `tile_off_y` The vertical distance between each tile
* `tile_width` The width of each tile
* `tile_height` The height of each tile
* \*`grid_width` The width of the grid. As big as possible if not specified \*Optional\*
* \*`grid_height` The height of the grid. As big as possible if not specified \*Optional\*

### Examples