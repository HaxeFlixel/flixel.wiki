HaxeFlixel now incorporates a new more flexible concept of layers for C++ and neko targets. Previously to control the order of rendering graphics on C++ and neko it was necessary to create new `BitmapData` and `TileSheetData` objects, which required additional memory. 

There have been many significant changes as you may have noticed `TileSheetManager` class was removed in this version. Part of its functionality has been moved into a `TileSheetData` class (`TileSheetData` object management methods), some - in `FlxLayer` and `FlxState` classes. `TileSheetData` class has been moved to `org.flixel.system.layer package`.

`FlxState` objects now have a new private property called `_layers` – which is an array that contains links to all of the layers in this state. The draw order for layers is the same as the order of layers in this array.

The following methods for layer manipulation are available in `FlxState`:
```
getLayerAt(index:Int):FlxLayer
getLayerIndex(layer:FlxLayer):Int
getMaxIndex():Int
addLayer(Layer:FlxLayer):FlxLayer
addLayerAt(layer:FlxLayer, index:Int):FlxLayer
removeLayer(Layer:FlxLayer):FlxLayer
removeLayerAt(index:Int):FlxLayer
swapLayers(layer1:FlxLayer, layer2:FlxLayer):Void
swapLayersAt(id1:Int, id2:Int):Void
getLayerFor(KeyInBitmapCache:String):FlxLayer
```
I think their names and signatures, speak for themselves.

Each layer has a very interesting property - `atlas`, which is an object of the `Atlas` type. Atlases can contain one or more images. When using Atlases with many images, you can significantly reduce the number of drawTiles() method calls, which can have a positive effect on application performance.

There are 2 types of Atlases in current version:

1. Atlases that are created automatically. 
These Atlases are created when you create and add sprites. This type contains only one image. By default the sprites that use the same graphics also use the same layer, this is created automatically (Similar to a previous working version). These layers are also added to the state automatically and newly created sprites are automatically added to the these layers, which simplifies prototyping;

2. Atlases that you create. 
These Atlases may contain one or more images. They are one of the most important new features in this version.

This is an example of how we can create a new layer with an atlas:
```
// Atlases are available only for c++ and neko targets so far
#if (cpp || neko)
// Atlas constructor requires an unique name
var myLayer:FlxLayer = new FlxLayer("myLayer");
// The size and the name of the atlas is required.
// Atlas dimensions can have any value only limited by the device’s memory 
myLayer.atlas = FlxLayer.createAtlas(1024, 1024, "myLayer");
FlxG.state.addLayer(myLayer);
#end
```
We created a layer with an atlas of 1024 by 1024 pixels in this example. Now it's time to add a sprite to the layer:
```
#if (cpp || neko)
// The player is a sprite with graphics already loaded 
myLayer.add(player);
// We should add player sprite to state also
add(player);
#end
```
We add sprite’s graphics to the atlas by using layer’s `add()` method. Nothing will happen if the atlas already has this image. The application will invoke an error (or crash) if there isn’t enough space in atlas.

An important feature is the fact that different layers can use the same atlas (in some cases, it helps to reduce application’s memory consumption):
```
#if (cpp || neko)
var secondLayer:FlxLayer = new FlxLayer("secondLayer");
// Set the layer’s atlas
// Note that it will not change the atlas if the layer already contains any object 
secondLayer.atlas = myLayer.atlas;
FlxG.state.addLayer(secondLayer);
#end
```

If you dig into `FlxBasic` code, you'll notice that it has the layer property. This is an important reference to the object’s layer. I would like to highlight a number of features of this property:

1. Do not change this property directly. Use `add()` and `remove()` methods of layer instead;

2. `FlxGroups` has the layer property also, since it inherits from `FlxBasic`. All objects in the group (and those that will be added to the group later) will be added to the group’s layer if you add a group to that layer. Don’t add the group itself to the layer, if you do not want this behaviour, do it for the members of the group;

3. `FlxState` also has this layer property (which can be changed directly), since it inherits from `FlxGroup`. Be careful however with this property as if you set the state’s layer, the program will try to add any added to state object to this layer. Furthermore if the size of the atlas layer is insufficient, there will be an application error;

4. `FlxText` class is a special case as it can often change its appearance (when the text changes), so it is always in a separate layer (which you cannot change) for each of the objects of this class. The only way to control the order of drawing objects of this class is to change the order of layers (moving the layer up or down in the stack rendering).

You may notice slight delays (jumps in FPS) when you create an atlas and add a new image into it. It is recommended to add all the images in the atlas at the state's `create()` method to avoid this problem. In the next version we plan to add a separate application for atlas building (something like "Texture packer" but simpler) that will help to get rid of this disadvantage.

And finally one note about colors blending. There is only support for `NORMAL` and `ADD` so far. You may set the blend mode for a layer and for sprite in this layer. This will lead to blend mode change for all objects in that layer in both cases. If you want to have a different blend mode for a single sprite, you will need to create a new layer (with the same atlas) and set it's blend mode property individually.