Tools to edit the vertex masses of Geometry LODs.

⚠️ The panel is only visible in edit mode for the time being.

# Object Builder equivalent
![Object Builder mass](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/e8149c12-3dcb-4c27-872f-8a4696d9e736)

# Tool panel

![Vertex mass editing tool panel](https://github.com/MrClock8163/Arma3Toolbox/assets/48679831/ac52cd57-cc38-4f96-9285-0d31f05676f2)
![Vertex mass editing tool panel](https://github.com/MrClock8163/Arma3Toolbox/assets/48679831/c28c4776-ee1b-4dbc-b0fd-df3fb1c03cb0)

## Location
**Object Builder** tab in the 3D viewport sidebar.

## Properties
- Current Mass: sum of masses of selected vertices
- Mass: mass to use for operator functions
- Density: volumetric density to use to calculate mass distribution (kg/m3)

## Operators
- Set Mass On Each: set the mass of each selected vertex to the value set in the **Mass** property
- Distribute Mass: distribute the value of the **Mass** property equally among all selected vertices
- Mass From Density: calculate the volume of each geometry component and set vertex masses according to the **Density** property
- Clear Masses: remove all masses set on the object

# Process
In order to display and edit the **Current Mass** value, the vertices of the currently edited mesh is looped through upon every draw call of the UI property. To save computing power, the tool panel is disabled by default.

## Current mass

### Display
On every draw call of the **Current Mass** UI property, the vertices of the currently edited mesh are looped through, and the masses summed.

### Change
When the **Current Mass** property is changed, the sum of the masses on the selected vertices is calculated, then the difference of that sum and the new target mass is equally distributed among all selected vertices (the mass ratios between points are not equal before and after the change, the vertices; vertex masses can move away from 0, or become 0).

## Set Mass On Each
The mass of each selected vertex is set to the value of the **Mass** property.

## Distribute Mass
The value of the **Mass** property is divided by the number of selected vertices, and each selected vertex is assigned this value.

## Mass From Density
**!!! The operator recalculates the masses for the entire edited object, not just the current selection. !!!**

The edited mesh is split up into loose components. The volume of each component is calculated, then multiplied by the value of the **Density** property. The resulting mass value is then equally distributed among the vertices of the component.

**!!! The volume calculation only gives valid results if all the geometry components are closed and manifold. !!!**

## Clear Masses
The data layer containing the vertex masses is removed, effectively setting the mass of each vertex of the currently edited object to 0.