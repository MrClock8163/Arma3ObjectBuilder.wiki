# Tool panel

![Validation tool panel](https://github.com/MrClock8163/Arma3Toolbox/assets/48679831/3c0ef4bb-d5c3-4c65-8283-8c0ed1897c19)


## Location
**Object Builder** tab in the 3D viewport sidebar.

## Properties
- Detect Type: detect the LOD type of the object being validated (only works if the object is set to be a LOD)
- Type: LOD to validate object for
- Warnings Are Errors: count warnings as errors when evaluating the results

## Operators:
- Validate: run validation functions on the selected object

# Process
Validation is only supported for Geometry and Shadow Volume type LODs as other LODs do not have as strict requirements. The process is not infallible, the methods are rather simple and only check attributes that can be validated efficiently, it may not detect obscure issues.

## Geometry (and all sub-types)
Errors:
- **geometry is not contiguous**: the mesh is not closed, or there are edges that connect faces with opposing normals
- **concave edges**: there are concave edges in the mesh
- **component selections are not defined**: the `component####` selections are not defined in the model (only the existance of the selections is checked, not if anything is actually assigned to them)
- **vertex masses are not defined** (only for normal Geometry): the vertex masses on the mesh are not set

Warnings:
- **vertex mass is not defined for all vertices** (only for normal Geometry): one or more vertcies of the mesh have 0 mass applied to them
- **geometry is not triangulated, convexity is not definite**: the convexity check may not be valid (faces with more than 3 vertices can be concave themselves)

Info:
- distance of farthest point from object origin in meteres (world space transformations are not considered)

## Shadow Volume (and all sub-types)
Errors:
- **geometry is not contiguous**: the mesh is not closed, or there are edges that connect faces with opposing normals
- **geometry is not triangulated**: the mesh contains faces with more than 3 vertices
- **object has material(s) assigned**: there is at least 1 material assigned to the object
- **not all edges are sharp**: not all edges are marked sharp, or are part of flat shaded faces