A raster DTM stores height values in a regular grid. 
The DTM can be exported to the Esri ASCII grid format `*.asc`, that can be then imported into **Terrain Builder**.
**Terrain Builder** assumes reference coordinates in **UTM** projection.

The add-on only supports grids with equal resolution in both X and Y directions.
Each vertex of a DTM mesh represents a pixel of the exported raster.

# Location
The panel is visible for all mesh objects in the Object Data Properties of the Properties editor.

# Properties
![Raster DTM properties](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/b12f235d-6f85-47d8-8d31-beafe5c65b93)

## Raster Spacing
Side length of a raster cell.

## Origin
- Center: the reference origin is the center of the lower left cell
- Corner: the reference origin is the lower left corner of the lower left cell

## Easting
X coordinate of the reference origin.

## Northing
Y coordinate of the reference origin.

## NULL indicator
Placeholder value for cells where data does not actually exist.