### FlxSprite:
- When I loadGraphics/makeGraphics I need to check condition "_tileSheetData != null". If it's true then I need to destroy "_tileSheetData" and create new.

### FlxText: 
- need further investigation (but I think I'll need to avoid to use FlxText and replace it with standart TextField or FlxBitmapFont from FlixelPowerTools)
- in the calcFrame() method I need to destroy "_tileSheetData" if it exists (clear memory) and create it again.

### FlxObject:
- drawDebug() method

### FlxTileMap: need further investigation (need big rework of drawing methods)

### FlxCamera:
- make optional calls for different operations depending on the compilation target (cleanUp unnecessary calls for cpp) - see also "buffer", "screen" and "_flashBitmap" camera's properties.

### FlxG (or FlxGame???): 
- add clear() method for deleting TileSheetData when switching to another FlxState

### TileSheetManager:
- maybe add swapTileSheets(), setRenderIndex(), getRenderIndex(), methods for changing tileSheet's draw order
- add antialiasing property to TileSheetManager and TileSheetData

### FlxG and FlxDebugger are use additional "feeler" sprites for mouse events (on cpp target). Maybe I need to remove them then I finish new render system?

### FlxPath:
- drawDebug() method

### FlxTilemapBuffer

### See "// TODO" tags in source
### See "#if flash" tags in source (for example useHandCursor, colorTransform etc.)

### Maybe add drawing api to FlxSprite for faster line-drawing in cpp?