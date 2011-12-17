1. There is no support for blendMode on cpp target (because I chose the drawTiles method for rendering)
2. There is only uniform scaling for FlxSprites (see par.1). Only scale.x property affects the size of graphics.
3. Setting antialiasing property of FlxSprite will affect all FlxSprites which share the same bitmapData (see par.1)
4. On cpp target FlxText will be usable only for statical text fields (because it use bitmapData generation/manipulation which is slow on cpu)
5. Added "x", "y", "width" and "height" getters/setters on cpp target for better camera manipulation. For example, if you want to change camera's size and position (for a game with multiple cameras or in other case). Need to think more about it...
6. There are differencies in scaled FlxCamera posiotioning between flash and cpp.
7. Setting FlxCamera's alpha will affect only it's backgound but not everything else that is drawn on that camera (FlxSprite, FlxText, FlxTilemap etc.). It's NME's issue.
8. Because I chose drawTiles() method there are several additional methods for FlxSprite (FlxText, FlxButton) and FlxTilemap for draw-order control (will be).

9. Not rendering system specific but keyboard's letter keys are working but numpad keys not. It is also NME's issue

maybe I'll remember something else