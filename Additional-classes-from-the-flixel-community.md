- CameraScrollFix (from https://github.com/krix/CameraScrollFix) -- fixed version of FlxCamera (integrated in the core).
- FlxEmitterExt (from https://github.com/krix/ParticleTest) -- extended FlxEmitter that emits particles in a circle.
It also provides a new function "setMotion" to control particle behavior even more (this class can be found in "addons" package).
- FlxTilemapExt (from https://github.com/TheTurnipMaster/SlopeDemo) -- a Flixel Tilemap class that supports sloped tiles and one-way "cloud" tiles. This class is largely based on earlier versions by Dirk Bunk and several other people (this class can be found in "addons" package).
- FlxCaveGenerator (from http://forums.flixel.org/index.php/topic,2544.0.html) -- cellular automata level generator. The caves are random each time you call the function.

### Classes from Flixel Power Tools (https://github.com/photonstorm/Flixel-Power-Tools):
- FlxColor
- FlxControl
- FlxControlHandler
- FlxDelay
- FlxDisplay
- FlxGradient (I don't recommend you to intensively use it on cpp target, because it rely on bitmapData manipulation method which are terribly slow on cpp. So use it only for creation of statical images)
- FlxMath
- FlxVelocity
- FlxWeapon