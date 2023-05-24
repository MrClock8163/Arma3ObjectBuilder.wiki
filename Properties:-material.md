![Material with texture file](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/a931008d-3402-4d7d-a2e3-d4d13d4d1fcd)
![Material with procedural color](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/719df7dc-be49-4142-a00b-820f24a71de4)
![Material with raw texture string](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/1885f878-fd42-4378-a569-530ffa4aae10)

# Object Builder equivalent
![Object Builder face properties](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/1fd578d7-900e-4652-9f65-ee592723ca73)

# Location
The panel is visible for all materials in the Material Properties of the Properties editor.

# Properties
## Texture Source
### File
Path to the texture file. The path may be preprocessed during export depending on the [addon preferences](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Addon-preferences).

### Color
During export, a procedural color string is generated from the selected color and color type.

- Color Value: any RGBA color
- Color Type: standard texture type suffixes

![Color types](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/deaff586-9db3-4d66-8437-dc3053d30b42)

### Custom
Raw string to be written directly into P3D without modification.

## Material
Path to RVMAT file. The path may be preprocessed during export depending on the [addon preferences](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Addon-preferences).

## Translucent
Faces that has this material assigned get sorted to the end of the face list during export. Connections between faces are not considered during sorting, so alpha articats may still happen in edge cases.