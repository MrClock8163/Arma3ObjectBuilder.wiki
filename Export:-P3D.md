![Export P3D options](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/79670b5e-5a41-4821-a1e7-ff50d3b0f746)

For information about preparing a scene for export to P3D, visit the [P3D setup](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Setup:-P3D) page.

# Location
`File >> Export >> Arma 3 model (.p3d)`

# Properties
## Selected Only
Only export selected LODs.

## Validate Meshes
Validate LOD meshes before export. Invalid data is removed from the objects (duplicate faces, duplicate edges, etc.)

## Apply Modifiers
Apply the modifiers on the LOD objects. The modifiers are applied before the sub-objects are merged into the parent LOD object, so they can have different modifiers.

## Apply Transforms
Apply world space transforms to LOD objects, otherwise the object coordinate system is exported.

## Custom Normals
Export custom vertex split normals.

# Process
1. LOD objects are selected from either the entire scene, or from the currently selected objects
2. modifiers are applied to the sub-objects of LODs (if applicable)
3. sub-objects and proxy objects are merged into their respective LOD objects
4. world space transformations are applied to LOD objects (if applicable)
5. preprocessed LOD objects are written to the output P3D one by one