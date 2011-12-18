### Port Mode demo for the proof

### FlxText: You'll need to avoid to use FlxText for dynamic text. It's usable only for static texts.

### Add FlxTextField class for text which will extend FlxSprite and use array of TextFields for rendering text thus it will be updated by Flixel core (it will not support rotation for text). And it will not use bitmap operations (except if you want to draw it to another FlxSprite).

### FlxBitmapFont:
- make it work with the new render system
- make bitmap tilelist for nokia font

### Change tileSheet drawing according to new NME's API on SVN. That's easy because I centralized rendering code.

### FlxSprite:
- load default graphic in constructor causes crash error

### Asset management:
- rewrite methods for adding new graphics to the image cache of the game (using asset path as the key)

### FlxG, FlxGame, FlxButton and FlxDebugger are use additional "feeler" sprites for mouse events (on cpp target). Maybe I need to remove them then I finish new render system?

### FlxG and FlxGame:
- clear plugin list when switching to another state. This is original Flixel's issue

### Need to view all the code after new system will be "finished"

### See "// TODO" tags in source