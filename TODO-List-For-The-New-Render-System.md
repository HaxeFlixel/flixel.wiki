### Port Mode demo for the proof

### FlxBitmapFont:
- make it work with the new render system
- make bitmap tilelist for nokia font

### Change tileSheet drawing according to new NME's API on SVN (after next release candidate or official release will be out). That's easy because I centralized rendering code (see TileSheetManager and TileSheetData classes).

### FlxSprite:
- load default graphic in constructor causes crash error

### Asset management:
- rewrite methods for adding new graphics to the image cache of the game (using asset path as the key)

### FlxG, FlxGame, FlxButton and FlxDebugger are use additional "feeler" sprites for mouse events (on cpp target). Maybe I need to remove them then I finish new render system?

### FlxG and FlxGame:
- clear plugin list when switching to another state. This is original Flixel's issue

### Need to view all the code after new system will be "finished"

### See "// TODO" tags in source