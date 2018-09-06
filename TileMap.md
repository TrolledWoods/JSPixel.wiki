# Description
A tilemap is an object that makes it easier to render a grid of textures. This is useful for rendering levels in games, drawing backgrounds, et.c.

# Constructors
## Summary
* [`TileMap(map, width, height, draw_tile)`](#tile_map) Creates a new tilemap with a specified map and some way to render each tile
* [`CreateFilledTileMap(default_tile, width, height, draw_tile)`](#create_filled) Creates a new tilemap filled with the default tile that you specified

## <a name="tile_map">TileMap</a>
### Description
Creates a new tilemap with predefined mapdata, width, height and renderfunction

### Parameters
* `map` The map data for the tilemap. An array with elements of your choice(The draw_tile function has to draw each of them to the screen
* `width` The width of the map
* `height` The height of the map

### Examples
```js
// Create a tilemap that draws a 3 by 3 checkerboard
let map = new TileMap([
    0, 1, 0, 
    1, 0, 1, 
    0, 1, 0], 3, 3);

// Draw that tilemap on a screen
let screen = new Screen(document.getElementById('canvas'));
screen.DrawTileMap(map, 0, 0, screen.width, screen.height, 1, 1, screen.width / 3, screen.height / 3, 
    (screen, tile, x, y, width, height) => {
        screen.DrawRect(x, y, width, height, tile === 1 ? "white" : "black");
    });
```

## <a name="create_filled">CreateFilledTileMap</a>
### Description
Creates a tilemap that's completely filled with a certain tile

### Parameters
* `default_tile` The tile that's going to fill up the entire tilemap
* `width` The width of the map
* `height` The height of the map

### Examples
```js
// Create a tilemap that has an white dot surrounded by black dots
let map = CreateFilledTileMap(0, 3, 3);
map.SetTile(1, 1, 1);

// Draw that tilemap on a screen
let screen = new Screen(document.getElementById('canvas'));
screen.DrawTileMap(map, 0, 0, screen.width, screen.height, 1, 1, screen.width / 3, screen.height / 3, 
    (screen, tile, x, y, width, height) => {
        screen.DrawRect(x, y, width, height, tile === 1 ? "white" : "black");
    });
```