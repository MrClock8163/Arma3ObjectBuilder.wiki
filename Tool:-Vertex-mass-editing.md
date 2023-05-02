# Tool panel

![Vertex mass editing tool panel](https://user-images.githubusercontent.com/48679831/235651174-cde99e04-4a07-4013-9eb3-bc5a9f30e895.png)

## Location
**Object Builder** tab in the 3D viewport sidebar.

## Properties
- Current Mass: sum of masses of selected vertices
- Mass: mass to use for operator functions

## Operators
- Set Mass On Each: set the mass of each selected vertex to the value set in the **Mass** property
- Distribute Mass: distribute the value of the **Mass** property equally among all selected vertices
- Clear Masses: remove all masses set on the object

# Process
In order to display and edit the **Current Mass** value, the vertices of the currently edited mesh is looped through upon every draw call of the UI property. To save computing power, the tool panel is disabled by default.

## Current mass

### Display:
On every draw call of the **Current Mass** UI property, the vertices of the currently edited mesh are looped through, and the masses summed.

### Change:
When the **Current Mass** property is changed, the sum of the masses on the selected vertices is calculated, then the difference of that sum and the new target mass is equally distributed among all selected vertices (the mass ratios between points are not equal before and after the change, the vertices; vertex masses can move away from 0, or become 0).

## Set Mass On Each
The mass of each selected vertex is set to the value of the **Mass** property.

## Distribute Mass
The value of the **Mass** property is divided by the number of selected vertices, and each selected vertex is assigned this value.

## Clear Masses
The data layer containing the vertex masses is removed, effectively setting the mass of each vertex of the currently edited object to 0.