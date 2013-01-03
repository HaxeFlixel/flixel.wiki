The Layer system, which was introduced in the version (1.07), wasn't as flexible as many wanted, and needed to be written on a case by case basis. To address these problems, I've replaced it with a "new" system of graphics rendering, which incorporates the best of the layer system, but makes it more flexible. 

The new approach doesn't use layers at all, and now the order of rendering graphics on native platforms is exactly the same as on Flash. This approach is very close to the original layer approach in performance. 

Here are the comparative results of the test [FlixelBunnyMark](https://github.com/Beeblerox/HaxeFlixelDemoes/tree/master/FlixelBunnyMark) on my computer:
```
Number of bunnies		Layer system	        New DrawStack system
10000				59			59
15000				51			47
20000				41			38
25000				33			30
30000				28			25
```
Now, each of FlxBasic objects have an `atlas` property (instead of `layer` in the previous version). Atlases are of two types:

1. atlases that are created automatically. They contain only one image. By default, the sprites that use the same graphics, also use the same atlas. This is created automatically. These atlases are automatically added to the atlas cache, and they are automatically assigned to created sprites, which simplifies prototyping;

2. atlases that you create. They may contain one or more images. Atlas creation has changed a little bit and now it looks like this:
```
var myAtlas:Atlas = FlxG.state.createAtlas("atlasName", atlasWidth, atlasHeight);
// That's it. Your atlas has been created and added to atlas cache. You can assign it to objects now:
mySprite.atlas = myAtlas;
```
Now our sprite uses this atlas for rendering.

I would like to highlight a number of features of the `atlas` property:

1. `FlxGroups` has the `atlas` property also, since it inherits from `FlxBasic`. All objects in the group (and those that will be added to the group later) will be added to the group’s `atlas` if you add a group to that `atlas`. Don’t add the group itself to the `atlas`, if you do not want this behaviour, do it for the members of the group;

2. `FlxState` also has this `atlas` property, since it inherits from `FlxGroup`. Be careful however with this property as if you set the state’s `atlas`, the program will try to add any added to state object to this `atlas`. Furthermore if the size of the `atlas` is insufficient, there will be an application error;

3. `FlxText` class is a special case as it can often change its appearance (when the text changes), so for each of the objects of this class there is a separate `atlas`, you will not be able to change it (in the next version I plan to slightly change this behavior for text objects with static text).

You may notice slight delays (jumps in FPS) when you create an `atlas` and add a new image to it. It is recommended to add all images to the `atlas` in the state's create() method to avoid this problem. 

Let’s see a [ParticlesDemo](https://github.com/Beeblerox/HaxeFlixelDemoes/tree/master/ParticlesDemo) which will show us how we can significantly reduce the number of `drawTiles()` calls. In `PlayState` class have this piece of code (lines 92-95):
```
#if (cpp || neko)
var myAtlas = createAtlas("particles", 128, 128);
theEmitter.atlas = myAtlas;
#end
```
As you can see, this code creates an atlas and assigns it to a particle emitter where particles have different graphics. If you comment out this block of code, compile the application in debug mode and open the debugger panel (with `~` key), then you’ll see that the average number of `drawTiles()` calls would be around **206** (which is quite a lot). Now try and compile the application without commenting out this code. You’ll see that the average number of `drawTiles()` calls is around **8**. Such a decrease in the number of rendering calls is especially important for mobile applications. 