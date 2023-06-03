# Arma 3 Object Builder

<p align="center">
    <img src="https://user-images.githubusercontent.com/48679831/234586977-11b040ca-5a7c-422c-bf0d-69d492c51a36.png" width="200">
</p>

## About the project

Arma 3 Object Builder borrows it's name from the infamous **Object Builder** application that's used for importing models to the P3D model format of Arma 3. While Object Builder bears some modelling functionality, it's by no means adequate by today's standards. Because of this, the need arose to create an alternative, and so Alwarren developed the **ArmAToolbox** which makes it possible to import and export animation and model files for Arma 3.

This project's goal is to rework the original [ArmAToolbox](https://github.com/AlwarrenSidh/ArmAToolbox) by Alwarren, which has been in use by modders for many years. Since it's release, the code base of the ArmAToolbox became quite cluttered with unused code and broken features (eg.: due to Blender API changes). This project aims to correct this, and bring elements of the workflow more in-line with the design of Blender, while also creating new tools to further aid mod development.

The project is originally a fork of Alwarren's prository, but in reality instead of consisting of smaller changes to be merged into the main repository, it turned into a full rewrite of the add-on. Eventually, this repository will be detached from Alwarren's work to avoid confusion, and the ArmAToolbox code base removed.

## Main features (including planned items)
- [x] **Import:**
  - [x] [P3D](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Import:-P3D):
    - [x] import mesh data
    - [x] import proper vertex split normals
    - [x] separate proxy handling
    - [x] grouping LODs by logical types
  - [x] [ASC](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Import:-ASC) (Esri ASCII grid)
- [x] **Export:**
  - [x] [P3D](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Export:-P3D):
    - [x] export mesh data
    - [x] export proper vertex normals
    - [x] support sub-objects to LODs
    - [x] handling of texture and material data
    - [x] handling of translucent faces
  - [x] [RTM](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Export:-RTM):
    - [x] static poses
    - [x] full animations
  - [x] [ASC](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Export:-ASC) (Esri ASCII grid)
- [x] **Tools:**
  - [x] [Vertex Mass Editing](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Tool:-Vertex-Mass-Editing)
    - [x] manual editing
    - [x] mass distribution
    - [x] mass from density
  - [x] [Proxies](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Tool:-Proxies)
    - [x] proxy extraction
    - [x] object coordinate system re-alignment
    - [ ] join as proxy
  - [x] [Hit Point Cloud](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Tool:-Hit-Point-Cloud)
  - [x] [RTM Frames](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Tool:-RTM-Frames)
    - [x] add frame range
    - [x] add frames from timeline
  - [x] [Validation](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Tool:-Validation)
  - [x] [Conversion](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Tool:-Conversion)
- [x] **Utility functions:**
  - [x] Find Non-Convexities
  - [x] Find Non-Closed
  - [x] Find Components
  - [x] Convex Hull
  - [x] Component Convex Hull
  - [x] Delete Unused Vertex Groups