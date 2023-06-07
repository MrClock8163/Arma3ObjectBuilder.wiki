# Tool panel

![Proxies tool panel](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/b40942d8-9a40-443c-9f69-3550f8ad573d)


## Location
**Object Builder** tab in the 3D viewport sidebar

## Operators
- Align With Object
- Realign Coordinate System
- Extract Proxy

# Process
## Align With Object
ℹ️ The operator is only available when a proxy object and a target obejct are selected. The target object must be the active object.

The worlds transformation matrix of the proxy object is made equal to the matrix of the target object.

From - To:

![kép](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/9f8ec689-bb31-43f4-bc9c-fa840e9713a7)
![kép](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/dcaf22c5-5aaf-4f76-9b27-2b0b47bb5c98)

## Realign Coordinate System
ℹ️ The operator is only available when a proxy object is selected (and nothing else).

During the editing, the object coordinate system of a proxy object may be altered intentionally, or by accident. This tool provides an easy way to re-align the coordinate system with the coordinate system defined by the proxy triangle.

From - To:

![kép](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/6a6be903-4015-4e5f-9eeb-48538ae46a03)
![kép](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/f32cdc6f-1b54-4a6e-9ca8-b1276d139d1e)

## Extract Proxy
ℹ️ The operator is only available when a proxy object is selected (and nothing else), and the set proxy file path exists in the current file system.

In Object Builder:

![kép](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/2e264733-53d3-4f1c-90d8-c48767bc59a5)

The 1st LOD of the referenced proxy model is imported in place of the selected proxy.
