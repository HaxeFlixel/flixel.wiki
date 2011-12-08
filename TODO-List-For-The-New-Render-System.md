### FlxSprite:
- rotation (for non-baked sprites) 
- scale (for cpp target only uniform scaling will be supported)
- antialiasing (will affect all sprites with the same bitmapData instance)
- stamp() method
- drawLine() method
- fill() method
- replaceColor() method
- setPixels() method
- pixelsOverlapPoint() method (maybe, but it will be very slow)
- make optional calls for different operations depending on the compilation target (cleanUp unnecessary calls for cpp)

### FlxText: need further investigation (but I think I'll need to avoid to use FlxText and replace it with standart TextField or FlxBitmapFont from FlixelPowerTools)

### FlxTileMap: need further investigation (need big rework of drawing methods)

### FlxCamera:
- add scrollRect property to camera's flashSprite
- make optional calls for different operations depending on the compilation target (cleanUp unnecessary calls for cpp)

### FlxG (or FlxGame???): 
- add clear() method for deleting TileSheetData when switching to another FlxState

### TileSheetManager:
- maybe add swapTileSheets(), setRenderIndex(), getRenderIndex(), methods for changing tileSheet's draw order
