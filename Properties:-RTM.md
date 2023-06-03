# Location
The panel is visible for all armature objects in the Object Data Properties of the Properties editor.

# Properties
![RTM properties with manual motion vector](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/a3d224d3-c043-4e09-aab8-fa639ff71753)
![RTM properties with calculated motion vector](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/3386dbb9-005c-4e43-95cd-c5f395b9a5bf)

## Motion Source
### Manual
The motion vector is explicitly set as a 3D vector.

### Calculated
The motion vector is the motion of the reference bone between the first and last frames.

If the reference bone is not set, or the bone no longer exists, the exporter reverts back to the manual value

## Frames
The frame list contains the timeline indices of keyframes that should be exported to RTM.
Next to the indices are displayed the the phase values relative to the render range set in the animation timeline.
During the animation in Arma 3, the phase value goes from 0.0 to 1.0. The phase value of a frame indicates when the frame occures in the animation.

![Render range](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/1a324877-17ed-4f7a-bbe6-2b82d1194206)

⚠️ If the render range is not set properly, the animation will be "squised" or "streched and clipped" in the RTM.

```
animation_range = frame_end - frame_start
phase = (index - frame_start) / animation_range
```