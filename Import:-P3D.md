![Import P3D options](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/9e53c779-6419-4b55-997d-32e9f9072948)

Every LOD is imported as a separate object in the scene. By default, the proxies are separated from the LOD objects and parented back to them to allow easier manipulation.

Materials are created for every texture-material combination in the P3D.

For more information, see the [P3D setup](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Setup:-P3D) page.

# Location
`File >> Import >> Arma 3 P3D (.p3d)`

# Properties
## Validate Meshes
Validate LOD meshes after import. Invalid data is removed from the objects (duplicate faces, duplicate edges, etc.)

## Enclose In Collection
Enclose the imported LODs in a collection named after the file imported.

![Enclosed in collection](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/9335f04b-e927-4439-ac1c-b1dc13a016c6)

## Group By
Group the imported LODs into collections.
- Type: group LODs by their logical types

![Group by type](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/abdb6a5c-6334-4cc7-b8da-7f54aac72c05)
- None: do not group LODs

## Allow Additional Data
Allow additional data layers to be imported from P3D in additional to pure mesh data.

## Additional Data
- Custom Normals: split vertex normals
- Named Properties: named properties of LODs
- Vertex Mass: vertex messes for geometry LODs
- Selections: named selections/vertex groups
- UV Sets: UV channels
- Materials: material and texture data

## Proxy Action
The options are only enabled if the **Selections**, and **Allow Additional Data** properties are enabled.

- Nothing: proxies are not separated from the LOD object (their path data is lost due to Blender UI limitations)
- Separate: proxies are separated from, and parented to the LOD objects, their properties are set up
- Purge: proxies are separated from the LOD objects and deleted