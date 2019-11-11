Tweener is a tool similar to TweenMachine or aTools/animBot. It allows you to quickly create inbetweens or adjust existing keys by interpolating towards adjacent keyframes, and can speed-up your workflow when creating breakdowns and inbetweens.

## Requirements

Maya 2017 Update 3 or later.

## Auto Installation

Download [tweener-install.py](https://github.com/mortenblaa/maya-tweener/raw/master/tweener-install.py) and drag 
the file into Maya's viewport. If you prefer to manually install the plug-in, refer to the **Installation** wiki page.

The Tweener tool can then be opened from the shelf or with the MEL command `tweener;`

## Tool Overview

### The Window

The tool window consists of the various in-between modes, additional features, presets and the slider used for favouring the pose before/after.

[[https://github.com/mortenblaa/maya-tweener/blob/master/tweener-screenshot.png]]

### In-between Modes

| Icon | Mode | Description |
| :---: | :--- | :--- |
| <img src="https://github.com/mortenblaa/maya-tweener/blob/master/icons/between.svg" width="20" height="20"> | Between | Interpolates between two adjacent keys, ignoring the current key. |
| <img src="https://github.com/mortenblaa/maya-tweener/blob/master/icons/towards.svg" width="20" height="20"> | Towards | Interpolates towards two adjacent keys based on the current key. |
| <img src="https://github.com/mortenblaa/maya-tweener/blob/master/icons/average.svg" width="20" height="20"> | Average | Interpolates towards the average value of the selected keys. |
| <img src="https://github.com/mortenblaa/maya-tweener/blob/master/icons/curve.svg" width="20" height="20"> | Curve | Interpolates along the curve formed by the two adjacent keys' tangents. |
| <img src="https://github.com/mortenblaa/maya-tweener/blob/master/icons/default.svg" width="20" height="20"> | Default | Interpolates towards or away from the default value of each attribute. |

### Additional Buttons

| Icon | Name | Description |
| :---: | :--- | :--- |
| <img src="https://github.com/mortenblaa/maya-tweener/blob/master/icons/overshoot.svg" width="20" height="20"> | Overshoot | Extends the interpolation from `[-100:100]` to `[-200:200]` and allows you to go past the target. |
| <img src="https://github.com/mortenblaa/maya-tweener/blob/master/icons/keyhammer.svg" width="20" height="20"> | Key Hammer | Adds a key for every attribute for any key on selected objects. The manual equivalent method would be to go to the first key and press `S`, go to the next keyframe and press `S`, go to the next keyframe and press `S` etc. for every keyframe. |
| <img src="https://github.com/mortenblaa/maya-tweener/blob/master/icons/tick-special.svg" width="20" height="20"> | Special Tick Color | Sets the current frame, selected keys, or time range to the special keyframe tick color. |
| <img src="https://github.com/mortenblaa/maya-tweener/blob/master/icons/tick-normal.svg" width="20" height="20"> | Normal Tick Color | Sets the current frame, selected keys, or time range to the normal keyframe tick color. |

- in-between modes
- features
- hotkeys
- installation
- uninstallation