For information about creating and setting up a DTM object, visit the [DTM setup](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Setup:-raster-DTM) page.

# Location
`File >> Export >> Esri Grid ASCII (.asc)`

# Process
1. DTM properties are read and written into the file header
2. DTM vertices are sorted into raster rows (left -> right, top -> down)
3. Z values of the DTM are written to the file