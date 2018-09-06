# Description
A tilemap is an object that makes it easier to render a grid of textures. This is useful for rendering levels in games, drawing backgrounds, et.c.

I would suggest that the tiles don't care about where they are since most logic is relative, the tiles should only care about their surroundings

A tile is considered empty if it's value is null. Tile that are null won't trigger the rendering function, but they will be included in tile logic.

# Constructors
## Summary
* [`TileMap(map, left, top, right, bottom)`](#tile_map) Creates a new tilemap with a specified map
* [`CreateFilledTileMap(default_tile, left, top, right, bottom draw_tile)`](#create_filled) Creates a new tilemap filled with the default tile that you specified

## <a name="tile_map">TileMap</a>
### Description
Creates a new tilemap with predefined mapdata, width, height and renderfunction

### Parameters
* `map` The map data for the tilemap. An array with elements of your choice(The draw_tile function has to draw each of them to the screen
* `left` How far left the tiles go
* `top` How far up the tiles go
* `right` How far right the tiles go
* `bottom` How far to the bottom the tiles go

### Examples
```js
// Create a tilemap that draws a 3 by 3 checkerboard
let map = new TileMap([
    0, 1, 0, 
    1, 0, 1, 
    0, 1, 0], -1, -1, 1, 1);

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
* `left` How far left the tiles go
* `top` How far up the tiles go
* `right` How far right the tiles go
* `bottom` How far to the bottom the tiles go

### Examples
```js
// Create a tilemap that has an white dot surrounded by black dots
let map = CreateFilledTileMap(0, -1, -1, 1, 1);
map.SetTile(1, 1, 1);

// Draw that tilemap on a screen
let screen = new Screen(document.getElementById('canvas'));
screen.DrawTileMap(map, 0, 0, screen.width, screen.height, 1, 1, screen.width / 3, screen.height / 3, 
    (screen, tile, x, y, width, height) => {
        screen.DrawRect(x, y, width, height, tile === 1 ? "white" : "black");
    });
```

# Methods
## Summary
* [`SetTile(new_tile, x, y)`](#set_tile) Sets the tile at the position to the new tile
* [`GetTile(x, y)`](#get_tile) Returns the tile at the position
* [`RunTileFunction(func)`](#run_tile_func) Runs `func` on each tile. 
* [`Insert(tile_map, x, y, *r_x, *r_y, *r_width, *r_height)`](#insert) Inserts a tilemap into this tilemap, optionally you can specify what region of the other tilemap should be copied
* [`GetArea(x, y, width, height)`](#get_area) Returns a new tilemap containing an area of this tilemap
* [`Move(x, y, width, height, new_x, new_y)`](#move) Moves an area of the tilemap to another area
* [`Fill(tile, x, y, width, height)`](#fill) Fills an area of the tilemap with the specified tile

## <a name="set_tile">SetTile</a>
### Description
Sets a tile at the specified location to the specified value

### Parameters
* `new_tile` The new tile that is going to replace the old tile
* `x` The x coordinate of the new tile
* `y` The y coordinate of the new tile

### Examples
```js
// Create a tilemap that has an white dot surrounded by black dots
let map = CreateFilledTileMap(0, -1, -1, 1, 1);
map.SetTile(1, 1, 1);

// Draw that tilemap on a screen
let screen = new Screen(document.getElementById('canvas'));
screen.DrawTileMap(map, 0, 0, screen.width, screen.height, 1, 1, screen.width / 3, screen.height / 3, 
    (screen, tile, x, y, width, height) => {
        screen.DrawRect(x, y, width, height, tile === 1 ? "white" : "black");
    });
```

## <a name="get_tile">GetTile</a>
### Description
Returns a tile at the specified location

### Parameters
* `x` The x coordinate of the tile
* `y` The y coordinate of the tile

### Examples
```js
let map = new TileMap(
['q', 'w', 'e', 
 'r', 't', 'y', 
 'g', 'u', 'd'], 0, 0, 3, 3);
console.log(map.GetTile(1, 2)); // Expected output: 'u'
```

## <a name="run_tile_func">RunTileFunction</a>
### Description
Runs a function on each tile in the tilemap

### Parameters
* `func` The function that is going to run over the entire tilemap.
  * Parameters in `func`
  * `get_rel_tile(x, y)` A function that returns the tile at `x + this.x` and `y + this.y`(Coordinates relative to this tile). This can return null, so make sure that your code handles null.
  * `set_rel_tile(tile, x, y)` A function that sets the tile at `x + this.x` and `y + this.y`(Coordinates relative to this tile) to the parameter tile

### Examples
```js
// Create a tile map and run a function over it
let map = CreateFilledTileMap(42, 0, 0, 0, 3);
map.RunTileFunction((get_rel_tile, set_rel_tile) => {
    console.log(get_rel_tile(0, -1)); // Get the tile above this one
});

// There should be four '42's in the log and one 'null'. 
// The order may vary between different versions of JSPixel
// (don't use the current order of operation and expect it to work with newer versions)
```