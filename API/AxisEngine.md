# AxisEngine

The AxisEngine Namespace holds the heart of AxisEngine, the object management system. All general classes/objects can be found here related to Worlds, Layers, or WorldObjects. The more specific parts of the AxisEngine reside in the sub-namespaces.

<hr/>

## Namespaces
* [AxisEngine.AxisDebug](https://github.com/axis7818/AxisEngine/wiki/AxisDebug)
* [AxisEngine.Physics](https://github.com/axis7818/AxisEngine/wiki/Physics)
* [AxisEngine.UserInput](https://github.com/axis7818/AxisEngine/wiki/UserInput)
* [AxisEngine.Visuals](https://github.com/axis7818/AxisEngine/wiki/Visuals))

<hr/>

## Classes

| Access Modifiers | Name | Description |
|:-----------------|:-----|:------------|
|public static|[AxisExtensions](https://github.com/axis7818/AxisEngine/wiki/AxisExtensions)|A collection of extension methods for classes from the Microsoft.Xna.Framework namespace.|
|public | [AxisMath](http://github.com/axis7818/AxisEngine/wiki/AxisMath) |A collection of generic Math and number operations. |
|public |[Circle](https://github.com/axis7818/AxisEngine/wiki/Circle)|Analogous to Monogame's 'Rectance' class. Describes a Circle by position and radius.|
|public abstract|[Layer](https://github.com/axis7818/AxisEngine/wiki/Layer)|Holds a collection of WorldObjects within a World.|
|public |[LayerEventArgs](https://github.com/axis7818/AxisEngine/wiki/LayerEventArgs)|Even Arguments regarding a Layer.|
|public abstract|[World](https://github.com/axis7818/AxisEngine/wiki/World)|Holds a collection of Layers and represents a single scene within the game.|
|public |[WorldChangingEventArgs](https://github.com/axis7818/AxisEngine/wiki/WorldChangingEventArgs)|Event Arguments for when the WorldManager is switching worlds.|
|public|[WorldManager](https://github.com/axis7818/AxisEngine/wiki/WorldManager)|Manages all Worlds within the game.|
|public abstract|[WorldObject](https://github.com/axis7818/AxisEngine/wiki/WorldObject)|Represents a single object within the world, and contains the basic properties to function within the Object Management System.|
|public|[WorldObjectEventArgs](https://github.com/axis7818/AxisEngine/wiki/WorldObjectEventArgs)|Event Arguments regarding a WorldObject|

<hr/>
