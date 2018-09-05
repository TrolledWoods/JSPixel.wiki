# Constructors
## Summary
* [`From Image`](#from_image) Creates a texture from an image
* [`From url/filepath`](#load_from_url) Loads a texture from a url

## <a name="from_image">From Image</a>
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

## <a name="load_from_url">Load from url/filepath</a>
### Description
Returns a promise that resolves with a texture from a url

### Parameters
* `path` The source of the texture
* `resolve` The texture that was loaded

### Examples
```js
LoadTexture(path);
```
### Arguments
* `path` | The path or url that the texture will be loaded from
* Returns a promise that resolves with a new [`Texture`]Texture


## Load several textures in parallel
### Arguments