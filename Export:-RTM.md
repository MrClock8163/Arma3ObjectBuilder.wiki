![Export RTM options](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/70107174-3df8-45c6-aecf-d3f922fe6495)

For information about preparing an animation for export to RTM, visit the [RTM setup](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Setup:-RTM) page.

# Location
`File >> Export >> Arma 3 animation (.rtm)`

⚠️ The option is only available if there is an armature selected in the scene, with 1 bone at least.

# Properties
## Static Pose
Export the currently selected frame as a static pose.

## Clamp To Range
Do not export frames outside of the set frame range.

## Start
Start of the frame range to export. (The value is updated to the Start value of the rendering range every time the export dialog is opened.)

## End
End of the frame range to export. (The value is updated to the End value of the rendering range every time the export dialog is opened.)

# Process
1. Armature bone names are collected and written to the output RTM (only those bones that only have `a-z, A-Z, 0-9, _` characters in their name)
2. Motion vector is read or calculated and written to the output RTM
3. Frames are written to the output RTM
   1. Frame indices are gathered
      - frames added to the RTM frame list of the armature
      - if **Clamp To Range** is enabled, the list is clamped to the range defined by **Start** and **End**
      - if no frames were added to the RTM frame list, or none are in the export range, the export proceeds as static pose
      - for static poses, the frame currently selected in the timeline is exported (as phase 0.0 and 1.0)
   2. For all RTM frames, the transformation matrices of all bones are written to the output RTM