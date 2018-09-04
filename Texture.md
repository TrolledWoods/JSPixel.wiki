# Constructors


## From Image
```js
new Texture(image, crop_x, crop_y, crop_width, crop_height);
```
### Arguments

## Load from url/filepath
```js
LoadTexture(path);
```
### Arguments
* `path` | The path or url that the texture will be loaded from
* Returns a promise that resolves with a new [`Texture`]Texture


## Load several textures in parallel
### Arguments