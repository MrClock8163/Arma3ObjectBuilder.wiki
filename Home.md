# Arma 3 Object Builder

<p align="center">
    <img src="https://user-images.githubusercontent.com/48679831/234586977-11b040ca-5a7c-422c-bf0d-69d492c51a36.png" width="200">
</p>

## About the project

Arma 3 Object Builder borrows it's name from the infamous **Object Builder** application that's used for importing models to the P3D model format of Arma 3. While Object Builder bears some modelling functionality, it's by no means adequate by today's standards. Because of this, the need arose to create an alternative, and so Alwarren developed the **ArmAToolbox** which makes it possible to import and export animation and model files for Arma 3.

This project's goal is to rework the original [ArmAToolbox](https://github.com/AlwarrenSidh/ArmAToolbox) by Alwarren, which has been in use by modders for many years. Since it's release, the code base of the ArmAToolbox became quite cluttered with unused code and broken features (eg.: due to Blender API changes). This project aims to correct this, and bring elements of the workflow more in-line with the design of Blender, while also creating new tools to further aid mod development.

The project is originally a fork of Alwarren's prository, but in reality instead of consisting of smaller changes to be merged into the main repository, it turned into a full rewrite of the add-on. Eventually, this repository will be detached from Alwarren's work to avoid confusion, and the ArmAToolbox code base removed.

## Goals / Planned changes

- Create a more fleshed out P3D importing functionality
  - Options to group LODs
  - Better proxy management
  - Processing data currently discarded by the ArmAToolbox (vertex split normals)
- Provide a better solution to proxy manipulation
- Bring the UI more in line with the design of Blender
  - Object and material properties belong to the properties panel
  - Tools belong to the 3D viewport
  - Remove redundant functions
  - Clear up confusing tool names
  - Add descriptive tooltips to properties
- Provide additional tools (open to suggestions)
  - More fleshed out hit points generator
  - LOD validation utility functions