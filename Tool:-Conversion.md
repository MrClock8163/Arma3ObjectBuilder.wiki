Tool to programmatically convert the object setups from the ArmaToolbox (ATBX) version, to the requirements of this add-on (A3OB).

# Tool panel

![Conversion tool panel](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/249293d4-fd86-4db8-97a0-26a0deb828ac)

## Location
**Object Builder** tab in the 3D viewport sidebar

## Properties
- Selected Only: only try to convert the selected objects
- Types: types of objects to convert
  - LOD
  - DTM
  - Armature
- Cleanup: remove/reset the ATBX properties
- Dynamic Object Naming: enable Dynamic Object Naming for converted objects

## Operators
- Convert Setup: convert ATBX-style object setups to the A3OB system

# Process
The objects matching the requirements set by the **Selected Only** and **Types** properies. These objects are then processed according to their type. **Only visible objects are processed**.

## LOD
- Materials: the texture and material properties are matched to their A3OB counterparts
- Proxies: the proxies are separated from the LOD object and get parented to it, the proxy paths and indices are matched to their A3OB counterparts
- LOD properties: the LOD type, resolution and named properties are transferred to their A3OB counterparts
- Vertex masses: the vertex masses are copied to the corresponding A3OB data layer

## DTM
- DTM properties: the raster properties are directly matched to their A3OB countrparts

## Armature
- Motion vector: the motion vector is matched to the A3OB counterpart
- Frames: the RTM frames are copied to the corresponding A3OB list