### Check draw() methods of all FlxObject subclasses (see _bakedRotations and cameras properties) + use ID property of FlxCamera's instances.

### FlxBitmapFont:
- make it work with the new render system
- make bitmap tilelist for nokia font

### Asset management:
- rewrite methods for adding new graphics to the image cache of the game (using asset path as the key)

### FlxG, FlxGame, FlxButton and FlxDebugger are use additional "feeler" sprites for mouse events (on cpp target). Maybe I need to remove them then I finish new render system?

### FlxG and FlxGame:
- clear plugin list when switching to another state. This is original Flixel's issue

### Need to view all the code after new system will be "finished"

### See "// TODO" tags in source