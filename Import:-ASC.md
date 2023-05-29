![ASC import options](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/43d92f0f-c2dd-4e44-963a-a7106901f0e1)

Import a DTM saved into the ASCII Esri grid data exchange format. For general information about the format, visit the [Esri grid](https://en.wikipedia.org/wiki/Esri_grid) wikipedia page.

# Location
`File >> Import >> Esri Grid ASCII (.asc)`

# Properties
## Vertical Scaling
Scaling coefficient to apply to the raster values.

# Process
1. file header is read for parameters
2. raster data is read
3. 3D points are generated from raster data and cell size value
4. DTM faces are generated between points
5. DTM mesh is created
6. DTM properties are set according to the header parameters