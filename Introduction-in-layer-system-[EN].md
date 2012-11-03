As you may have noticed `TileSheetManager` class was removed in this version. Part of its functionality has been moved into a `TileSheetData` class (`TileSheetData` object management methods), some - in `FlxLayer` and `FlxState` classes. `TileSheetData` class has been moved to `org.flixel.system.layer package`.

Previously, to control the order of rendering graphics on C++ and neko targets it was necessary to create new `BitmapData` and `TileSheetData` objects, which required additional memory. Now there is new more flexible concept of layers that should replace this old system.

Now `FlxState` objects has a new private property called `_layers` – an array that contains links to all of the layers in this state. Drawing order is the same as the order of layers in this array.
There are following methods for layer manipulation in `FlxState`:
```
getLayerAt(index:Int)
getLayerIndex(layer:FlxLayer)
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

Each layer has a very interesting property - `atlas`, which is an object of `Atlas` type. Atlases can contain one or more images. Using atlases with many images, you can significantly reduce the number of drawTiles() method calls, which can have a positive effect on application performance.

There are 2 types of atlases in current version:

1. those that are created automatically when you create sprites. They contain only one image. By default, the sprites that use the same graphics, also use the same layer that is created automatically (this is similar to a previous working version). These layers are added to the state also automatically, which simplifies prototyping;

2. atlases that you create. They may contain one or more images. They are one of the most important new features in this version.
Look at how we can create a new layer with an atlas:
```
// Atlases are available only for c++ and neko targets so far
#if (cpp || neko)
// Atlas constructor requires an unique name
var myLayer:FlxLayer = new FlxLayer("myLayer");
// The size and the name of atlas are required.
// Atlas dimensions can have any value and limited only by the device’s memory 
myLayer.atlas = FlxLayer.createAtlas(1024, 1024, "myLayer");
FlxG.state.addLayer(myLayer);
#end
```
We created a layer with an atlas of 1024 by 1024 pixels in this example. Now it's time to add a sprite to the layer:
```
#if (cpp || neko)
// the player is a sprite with already loaded in a graphics 
myLayer.add(player);
#end
```
We add sprite’s graphics to the atlas by using layer’s `add()` method. Nothing will happen if the atlas already has this image. Application will invoke error (or crash) if there isn’t enough space in atlas.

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

If you dig into `FlxBasic` code, you'll notice that it had the layer property - a reference to the object’s layer. I would like to highlight a number of features of this property:

1. Do not change this property directly. Use `add()` and `remove()` methods of layer instead;

2. `FlxGroups` has layer property also, since it inherits from `FlxBasic`. All objects in the group (and those that will be added to the group later) will be added to the group’s layer if you add a group to that layer. Don’t add the group itself to the layer if you do not want this behavior, do it for the members of the group;

3. `FlxState` also has this layer property (which can be changed directly), since it inherits from `FlxGroup`. But be careful with this property in this class: if you set the state’s layer then program will try to add any added to state object to this layer. And if the size of the atlas layer is insufficient, there will be an application error;

4. `FlxText` class is a special case since it means that it can often change its appearance (when the text changes), so there is a separate layer (which you cannot change) for each of the objects of this class. The only way to control the order of drawing objects of this class is to change the order of layers (moving the layer up or down in the stack rendering).

And finally one note about colors blending. There is support only for `NORMAL` and `ADD` so far. You may set blend mode for a layer and for sprite in this layer. This will lead to blend mode change for all objects in that layer in both cases. So if you want to change it for a single sprite, you’ll have to create a new layer with the same atlas, and set it to the desired value.