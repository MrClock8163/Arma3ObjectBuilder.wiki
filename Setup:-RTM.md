This section aims to explain how to set up armature animations for [export to RTM](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Export:-RTM).

# Armature
![Armature in 3D viewport](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/5fe8cfc2-6cdc-4b6e-aee2-9149d704af3e)

![Armature in outliner](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/b6cf7710-201e-4f08-b411-4050498a9437)

An armature must have at least 1 bone to allow an RTM export.

## Properties
The properties for RTM animations are stored in armature objects. For more information, see the [RTM properties](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Properties:-RTM) page.

![kép](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/16139978-eec9-4fa0-a172-48e1abc74f60)

The most important property is the RTM frame list. All keyframes that should be exported need to be added to this list. The list displays the timeline index of the frame, and the phase value relative to the render range set in the timeline.

![Render range](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/df756a39-9f3d-42e9-b8da-3b641c5c54a6)

Frames can be added one by one manually, or in batch with the [RTM frame](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Tool:-RTM-Frames) tools.

