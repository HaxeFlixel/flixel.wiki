1. There is no support for blendMode on cpp target (because I chose the drawTiles method for rendering)
2. There is only uniform scaling for FlxSprites (see par.1). Only scale.x property affects the size of graphics.
3. Setting antialiasing property of FlxSprite will affect all FlxSprites which share the same bitmapData (see par.1)

maybe I'll remember something else