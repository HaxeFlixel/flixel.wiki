- CameraScrollFix (from https://github.com/krix/CameraScrollFix) -- fixed version of FlxCamera (integrated in the core).
- FlxEmitterExt (from https://github.com/krix/ParticleTest) -- extended FlxEmitter that emits particles in a circle.
It also provides a new function "setMotion" to control particle behavior even more (this class can be found in "addons" package).
- FlxTilemapExt (from https://github.com/TheTurnipMaster/SlopeDemo) -- a Flixel Tilemap class that supports sloped tiles and one-way "cloud" tiles. This class is largely based on earlier versions by Dirk Bunk and several other people (this class can be found in "addons" package).
- FlxCaveGenerator (from http://forums.flixel.org/index.php/topic,2544.0.html) -- cellular automata level generator. The caves are random each time you call the function.
- FlxTilemapExt (from http://forums.flixel.org/index.php/topic,5398.0.html) -- tile to FlxSprite convertion function is added to FlxTilemap class.
- Flixel Pathfinding - Option for narrow diagonal movement (from http://forums.flixel.org/index.php/topic,5065.0.html) - is also added to FlxTilemap class. You can use this option by setting "WideDiagonal" additional parameter of findPath() method to false (default is true).
- FlxObject.followPath() autoStop fix (from https://github.com/AdamAtomic/flixel/pull/213). You can use this option by setting "StopWhenFinished" parameter of followPath() method.
- Now camera can fadeIn and fadeOut (from https://github.com/AdamAtomic/flixel/issues/190). You can use it by setting "FadeIn" parameter of fade() method (in FlxCamera and FlxG classes).
- added BTNTilemap class from Greg Lieberman (http://bullettimeninja.blogspot.com/2012/01/lasers-and-ray-casting.html) with fixed raycasting.
- Added rayHit() function to FlxTilemap that explicitly returns an FlxPoint if the ray hits anything, and returns null otherwise (https://github.com/AdamAtomic/flixel/pull/225). Default ray() function relies on passing a variable as reference to receive the hit result, which does not seem to work. 
- Added ZoomCamera class from Greg Lieberman (http://bullettimeninja.blogspot.com/2011/09/zoom-camera.html)
- Added OgmoLevelLoader class from Sam Batista.
- Added FlxTrail class from Gamma11 (http://forums.flixel.org/index.php?topic=6683.0)


### Classes from Flixel Power Tools (https://github.com/photonstorm/Flixel-Power-Tools):
- FlxBar
- FlxBitmapFont
- FlxButtonPlus
- FlxCollision (pixelPerfectCheck() method works on flash only!!!).
- FlxColor
- FlxControl
- FlxControlHandler
- FlxDelay
- FlxDisplay
- FlxExtendedSprite
- FlxGradient (I don't recommend you to intensively use it on cpp target, because it rely on bitmapData manipulation method which are terribly slow on cpp. So use it only for creation of statical images)
- FlxGridOverlay
- FlxMath
- FlxMouseControl
- FlxVelocity
- FlxWeapon
- MouseSpring
- FlxSpecialFX (supports only StarfieldFX now)
- BaseFX
- StarfieldFX