This section aims to explain how to set up objects in a Blender scene for [export to P3D](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Export:-P3D).

# LODs
![LOD setup in outliner](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/647146a9-434b-4c10-9379-a7e696499535)

## Main LOD object
A LOD is defined by an object set to be a P3D LOD.

![LOD properties](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/b5eecb71-3aea-45d7-916b-4c21153d28ab)

This object specifies the LOD type, resolution (if applicable) and named properties of the LOD. For more information, see the [LOD properties](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Properties:-LOD) page.

⚠️ The LOD object defines the coordinate system of the P3D. The export happens with coordinates relative to the object origin (not considering scaling). It is recommended to always apply the world space transformations of object before or during export.

⚠️ A LOD object must not have a parent object.

⚠️ Conflicting LOD types are not checked during export.

## Sub-objects
While sub-objects are not a necessity, the addon provides this feature to allow better organization of mesh sections if needed.

A sub-object is essentially an arbitrary mesh object parented to the LOD object. Sub-objects can have any new materials, modifiers, vertex groups defined on them, the data does not have to match the LOD object.

![Sub-objects in 3D viewport](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/700cd799-67fd-4038-b561-63c91aebe5a1)

![Sub-objects in outliner](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/917ed882-8414-4fdd-b1b7-86ee40ee1b8e)

During export, the sub-objects are merged into the LOD object.

⚠️ Sub-objects should not have the **Is P3D LOD** property turned on.

## Proxies
![Proxy proprties](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/ff5beb30-6d61-4f61-b325-d6bddbed3930)

Proxies are very similar to sub-objects. They must be parented to the LOD object (proxies cannot be merged into the LOD object like in the [ArmaToolbox](https://github.com/AlwarrenSidh/ArmAToolbox) workflow as that would cause the loss of proxy data).

Proxies can only be created through the `3D View >> Add >> Arma 3 Proxy` menu option. The option is only available when an object is selected in the viewport that does not have a parent object.

![Proxies in 3D viewport](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/fa6db739-ff81-45a3-943e-55ceec511b3d)

![Proxies in outliner](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/d20a2efb-9194-4985-a581-29f917eb1d92)

Proxy objects define the proxy paths and indices. For more information, see the [proxy properties](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Properties:-Proxy) page.

# Materials
![Material properties](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/d6dbeb78-295a-4c67-b314-52181b0b0ae1)


Material data can be set through the use of Blender materials. The materials hold special properties to define textures and RVMATs. For more information, see the [material properties](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Properties:-Material) page.

As with any Blender material, multiple objects can have the same material applied to them. This makes it easier to make changes to materials when necessary.

# Named Selections
![Named selections](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/023d28f6-a115-44b3-8b4a-37e95b7ee55c)

Named selections can be defined as vertex groups.

# Vertex Masses
![Vertex Mass Editing](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/bdf3dc7e-5138-4c65-8489-61e272fa2b8e)

The vertex masses for geometry LODs can be edited with the [Vertex Mass Editing](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Tool:-Vertex-Mass-Editing) tool.