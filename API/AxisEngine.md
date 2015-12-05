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
|public static|[AxisExtensions]()|A collection of extension methods for classes from the Microsoft.Xna.Framework namespace.|
|public |[Circle]()|Analogous to Monogame's 'Rectance' class. Describes a Circle by position and radius.|
|public abstract|[Layer]()|Holds a collection of WorldObjects within a World.|
|public |[LayerEventArgs]()|Even Arguments regarding a Layer.|
|public abstract|[World]()|Holds a collection of Layers and represents a single scene within the game.|
|public |[WorldChangingEventArgs]()|Event Arguments for when the WorldManager is switching worlds.|
|public|[WorldManager]()|Manages all Worlds within the game.|
|public abstract|[WorldObject]()|Represents a single object within the world, and contains the basic properties to function within the Object Management System.|
|public|[WorldObjectEventArgs]()|Event Arguments regarding a WorldObject|

<hr/>
