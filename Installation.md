# Installation

## Requirements

- **MuseScore 4** (the plugin is written for the MuseScore 4 plugin API and tested in MuseScore 4 on Windows, macOS and Linux). MuseScore 3 may work but is not tested.
- An open score with at least one pitched staff.

## Install from a release (recommended)

1. Go to the [latest release](https://github.com/emanuelemerlo/smart-piano-fingering/releases/latest) and download `musescore-smart-piano-fingering-vX.Y.Z.zip`.
2. Unzip it. Inside you find `README.txt`, `LICENSE.txt` and a folder called **`smart-piano-fingering`** containing `smart-piano-fingering.qml` and `smart-piano-fingering.png`.
3. Copy the whole `smart-piano-fingering` folder into your MuseScore plugins folder:

   | System | Default plugins folder (MuseScore 4) |
   |---|---|
   | Windows | `Documents\MuseScore4\Plugins\` |
   | macOS | `~/Documents/MuseScore4/Plugins/` |
   | Linux | `~/Documents/MuseScore4/Plugins/` |

   If you changed it, the actual folder is shown in MuseScore under **Preferences → General → Folders → Plugins**.
4. Start (or restart) MuseScore.
5. Open **Home → Plugins**, find **Smart Piano Fingering** and **enable** it.
6. Open a score: the plugin is now in the **Plugins** menu, under **Composing/arranging tools**.

## Install from the repository

Download `smart-piano-fingering.qml` and `smart-piano-fingering.png` from the [repository](https://github.com/emanuelemerlo/smart-piano-fingering) and copy **both files** into the plugins folder (they can stay in their own sub-folder). Keep the two files together: the PNG is the plugin's thumbnail.

## Updating to a new version

1. Download the new release.
2. Replace the old `smart-piano-fingering` folder (or the old `.qml` file) with the new one. Do not keep two copies, or MuseScore may list the plugin twice.
3. Restart MuseScore. If the plugin is disabled after the update, enable it again in **Home → Plugins**.
4. Open the dialog and check the version badge in its top-right corner.

## Uninstalling

Disable the plugin in **Home → Plugins**, then delete its folder from the plugins folder.

## The plugin does not appear?

See [[Messages and Troubleshooting]] → *The plugin is not listed*.
