### FlxText: You'll need to avoid to use FlxText for dynamic text (I think to replace it with standart TextField or FlxBitmapFont from FlixelPowerTools). It's usable only for static texts.

### FlxObject:
- drawDebug() method

### FlxTileMap + FlxTilemapBuffer: need further investigation (need big rework of drawing methods):
- loadMap() method rework (main priority)
- drawTilemap() method rework (main priority)
- updateTile() method rework
- makeDebugTile() method rework
- _debugRect - do I need it in cpp?

### FlxCamera:
- make optional calls for different operations depending on the compilation target (cleanUp unnecessary calls for cpp) - see also "buffer", "screen" and "_flashBitmap" camera's properties.

### TileSheetManager:
- maybe add swapTileSheets(), setRenderIndex(), getRenderIndex(), methods for changing tileSheet's draw order

### TileSheetData:
- maybe add additional parameter to addSpriteFramesData() method to define "center"-points of tiles. if it's null then "center" of tile is at it's geometrical center (0.5 * width, 0.5 * height). It is actual for FlxTilemap drawing.

### FlxG and FlxDebugger are use additional "feeler" sprites for mouse events (on cpp target). Maybe I need to remove them then I finish new render system?

### FlxPath:
- drawDebug() method

### Need to view all the code after new system will be "finished"

### See "// TODO" tags in source
### See "#if flash" tags in source (for example useHandCursor, colorTransform etc.)

### Maybe add drawing api to FlxSprite for faster line-drawing in cpp?