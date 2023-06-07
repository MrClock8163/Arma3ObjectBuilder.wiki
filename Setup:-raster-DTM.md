A DTM can be used for terrain creation in **Terrain Builder**.

# DTM mesh

![kép](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/aa9562dc-3d2a-49bc-96d4-8a615949d61b)

The terrain mesh can be made using any techniques, as long as the result follows some rules.
- the addon only supports exports of rasters with equal resolution in both X and Y directions
- the grid should be regular, there should be no deviation in the X and Y coordinates within rows and columns

❌:

![Incorrect raster layout](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/9baa443b-fd26-42a2-9d5c-72acfc079e58)

✔️:

![Correct raster layout](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/cf26f6de-cf6e-48a6-95e1-cc5bff8acd74)

- the X and Y coordinates do not have to be to scale as those will be defined by the **Raster Spacing** property in the exported file
- the Z coordinates are directly written into the exported file

# Properties
![Raster DTM properties](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/f91bc034-4cdc-4721-bc90-3617483ed070)

The DTM properties define the spacing of raster points, as well as the geolocation of the terrain (Terrain Builder expects UTM coordinates).

For more information, see the [DTM properties](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Properties:-raster-DTM) page.