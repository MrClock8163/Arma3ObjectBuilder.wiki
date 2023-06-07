Tools to perform bulk renaming/replacing operations.

# Tool panel
![Renaming tool panel](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/fb8a4729-6c7f-426a-9277-5428dc26957e)

## Location
**Object Builder** tab in the 3D viewport sidebar

## Bulk Replace
![Bulk Replace subpanel](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/97d0d725-8c2d-4ea6-8f2b-012d4bfeedd1)

The path list includes actual file paths, as well as the custom raw input values of materials.

- Filter: list of path types to show and operate on
- Refresh List: load/reload list of used paths
- From: original path to replace
- To: new path to replace old path with

### Replace Path
Searches for the currently selected path in all existing Arma 3 data in the blend file (restricted only by the **Filter** property), and replaces every occurance with the new path.

## Replace Root
![Replace Root subpanel](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/812ee1c8-53b2-4d9d-8662-c6d347eb20d8)

- From: path root to search for
- To: new path root to replace old root with
- Filter: list of path types to show and operate on

### Replace Root
Searches for paths beginning with the given root in all existing Arma 3 data in the blend file (restricted only by the **Filter** property), and replaces every occurance with the new path root.

## Vertex Groups
![Vertex Groups subpanel](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/4c983423-3549-4a97-a5ea-4d9a998ad1f8)

- From: vertex group name to search for
- To: new name to replace old name with
- Whole Name: only replace with whole name matches (when not enabled, allows replacement of partial group names)

### Rename Groups
ℹ️ The operator operates is only available if the **From** and **To** fields are not empty, and at least 1 object is selected.

Searches through the vertex groups of selected objects and replaces the matching names with the new name. If the **Whole Name** option is not enabled, the function replaces partial matches too (eg: From: `Left`, To: `Right`, original group name: `Left_Hand`, new group name: `Right_Hand`).