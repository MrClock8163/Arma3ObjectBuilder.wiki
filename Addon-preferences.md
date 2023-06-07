# General
![General prefernces](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/9d9206b3-b676-4ea2-aaf2-32ccbdcfe718)

## Show Tool Help Links
When the option is enabled, links to the documentation are displayed in the header of tool panels.

![kép](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/322beacf-9c8b-40cc-95d0-69e99fdcc65a)

# Paths
![Path preferences](https://github.com/MrClock8163/Arma3ObjectBuilder/assets/48679831/7c7ca060-ba2d-41a6-864e-c8c05a3bef68)

## Project Root
Root folder where the file paths for the project starts. The value of this field is used for exporting relative file paths, and reconstructing absolute file paths upon import.

## Export Relative
The **Project Root** is stripped from the file paths. The drive letter is stripped even if the file path does not start at the defined root folder.

## Reconstruct Absolute Paths
During import, the importer attempts to prepend the **Project Root** to the file paths, and restore the file extensions where appropriate. If the resulting path points to an existing file in the current file system, the reconstructed path is written to the appropriate properties. If the file does not exist, the path read from the P3D is used without modification.

## Custom Data
File path pointing to a JSON file defining personal data for certain properties.