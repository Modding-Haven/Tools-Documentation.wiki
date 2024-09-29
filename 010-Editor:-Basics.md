## Overview: 
010 Editor is professional hex and text editor, that can run templates and scripts on any file.
Most commonly used for running templates `.bt` on game files with the purpose of editing or reverse engineering.

Get the latest version of 010 Editor [here](https://www.sweetscape.com/download/010editor/).

## How to: Install Templates `.bt`
Open 010 Editor and select `Templates > View Installed Templates`

<img src="https://github.com/Modding-Haven/Tools-Documentation/blob/main/images/010-Basics/010-basics-01.png" height = 500>

From there select 'Add' and find the template `.bt` you want to install.

<img src="https://github.com/Modding-Haven/Tools-Documentation/blob/main/images/010-Basics/010-basics-02.png" height = 500>

Installed templates will automatically run on files they are made for.

> i.e.: ZIP.bt will run on .zip files

In some cases, the template might not run automatically, then you can just run it manually via
`Templates > [Template Name]` or `Templates > [Category Name] > [Template Name]`

<img src="https://github.com/Modding-Haven/Tools-Documentation/blob/main/images/010-Basics/010-basics-03.png" height = 500>

Some templates have a set category by default, but you can categorize them by adding a category name in the 'View Installed Templates' window highlighted in green above.

After running a template, a new window should appear called `Template Results`.
If you can't see your Template Results window. `Alt+4` or `View > Template Results`.

If you want to change your 'Template Results' window location, then right click anywhere on the 'Template Results' window and select `Template Results Position`.

<img src="https://github.com/Modding-Haven/Tools-Documentation/blob/main/images/010-Basics/010-basics-04.png" height = 500>

## Notes:

You can jump to a specific value by right clicking on it in the hex field and selecting 'Jump To Template Variable' or with the hotkey `Ctrl+J`

Some templates might use the 'Output' window to give you extra information. This can be found under `View > Output Windows > Output`.

If for some reason a value in Template Results doesn't make any sense `(like an RGB value is displayed as 377,o instead of 255)` right click on Template Results window and select `Column Display Format > Default`

You can drag on these little dividers to make the template results rows wider, to see names that are cut off.

<img src="https://github.com/Modding-Haven/Tools-Documentation/blob/main/images/010-Basics/010-basics-05.png" height = 500>