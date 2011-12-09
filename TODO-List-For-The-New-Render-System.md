### FlxSprite:
- antialiasing (will affect all sprites with the same bitmapData instance)
- stamp() method
- pixelsOverlapPoint() method (maybe, but it will be very slow)
- make optional calls for different operations depending on the compilation target (cleanUp unnecessary calls for cpp)

### FlxText: need further investigation (but I think I'll need to avoid to use FlxText and replace it with standart TextField or FlxBitmapFont from FlixelPowerTools)

### FlxTileMap: need further investigation (need big rework of drawing methods)

### FlxCamera:
- drawFX() method - problem with fading in flash
- make x, y, width, height getters/setters for better multiple cameras support
- make optional calls for different operations depending on the compilation target (cleanUp unnecessary calls for cpp)

### FlxG (or FlxGame???): 
- add clear() method for deleting TileSheetData when switching to another FlxState

### TileSheetManager:
- maybe add swapTileSheets(), setRenderIndex(), getRenderIndex(), methods for changing tileSheet's draw order
- add antialiasing property to TileSheetManager and TileSheetData

### FlxG and FlxDebugger are use additional "feeler" sprites for mouse events (on cpp target). Maybe I need to remove them then I finish new render system?

### See "// TODO" tags in source
### See "#if flash" tags in source (for example useHandCursor, colorTransform etc.)