### FlxText: You'll need to avoid to use FlxText for dynamic text (I think to replace it with standart TextField or FlxBitmapFont from FlixelPowerTools). It's usable only for static texts.

### FlxCamera:
- fix camera rotation for cpp
- fix camera zooming for cpp

### FlxSprite:
- load default graphic in constructor causes crash error

### Asset management:
- rewrite methods for adding new graphics to the image cache of the game (using asset path as the key)

### FlxG and FlxDebugger are use additional "feeler" sprites for mouse events (on cpp target). Maybe I need to remove them then I finish new render system?

### FlxG and FlxGame:
- clear plugin list when switching to another state. This is original Flixel's issue

### Need to view all the code after new system will be "finished"

### See "// TODO" tags in source
### See "#if flash" tags in source (for example useHandCursor, colorTransform etc.)