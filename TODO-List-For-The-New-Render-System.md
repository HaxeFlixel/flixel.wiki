### FlxText: You'll need to avoid to use FlxText for dynamic text (I think to replace it with standart TextField or FlxBitmapFont from FlixelPowerTools). It's usable only for static texts.

### FlxSprite:
- load default graphic in constructor causes crash error
- cleanUp the code for new render system

### Asset management:
- rewrite methods for adding new graphics to the image cache of the game (using asset path as the key)

### FlxInput + Keyboard:
- letter keys now working but numpad keys not. It is nme issue

### FlxObject:
- drawDebug() method
- add makeDebugTiles() method

### FlxTileMap + FlxTilemapBuffer: need further investigation (need big rework of drawing methods):
- drawTilemap() method rework - debug draw mode
- makeDebugTile() method rework (make it work only in flash)
- add makeDebugTiles() method
- cleanUp the code for new render system

### FlxCamera:
- fix multicamera support (some weird behavior) - make it support scaling
- make optional calls for different operations depending on the compilation target (cleanUp unnecessary calls for cpp) - see also "buffer", "screen" and "_flashBitmap" camera's properties.

### TileSheetData:
- add "isTilemap:Bool" property for faster FlxTilemap drawing (without, rgb-transformation, scaling, rotation and alpha) (maybe, could be hard)

### TileSheetManager:
- add swapTileSheets(), setTileSheetIndex(), getTileSheetIndex() methods for changing tileSheet's draw order.
- add "?isDebug:Bool=false" parameter to addTileSheet() method - for adding debug tileSheets (if it is true). They will be drawn after all FlxSprites and TileSheets.
- alter renderAll() method for drawing debug tilesheets.

### FlxG and FlxDebugger are use additional "feeler" sprites for mouse events (on cpp target). Maybe I need to remove them then I finish new render system?

### FlxPath:
- drawDebug() method

### Need to view all the code after new system will be "finished"

### See "// TODO" tags in source
### See "#if flash" tags in source (for example useHandCursor, colorTransform etc.)

### Maybe add drawing api to FlxSprite for faster line-drawing in cpp?