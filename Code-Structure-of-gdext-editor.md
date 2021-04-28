# Code Structure of gdext/editor
In this article you'll get to know where everything is in gdext/editor repo. We'll walk you through assets, scripts, etc.

## The `src` directory
The `src` directory contains all the source code for GDExt editor, *apart from Electron and Native APIs*. It contains 3 directories and 1 file:
`assets/` - this is where all the media and JSON files are located
`scripts/` - contains all the JavaScript code
`styles/` - contains CSS styles
`index.js` - main JS file for putting everything together
> Please note, that there's no index.html file, as it's being generated automatically by Webpack.

## Scripts
Here's a list of all the scripts inside `src/scripts`, as well as info on what they do:
| Script Name     | Script Function                                                                                                                                                  |
|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| actions.js      | Has code for action events (e.g. Level saving/loading, exiting or reloading the app, opening settings, etc.)                                                     |
| app.js          | Used to combine all of the app elements (navbar, main part and bottom part) together                                                                             |
| appelements.js  | Has code for all of the app elements, as well as events related to them (e.g. mouse events for canvas, editor events, etc.)                                      |
| buildPreview.js | todo                                                                                                                                                             |
| canvas.js       | An API to communicate with the renderer (GDRenderW) and the level.                                                                                               |
| decodesave.js   | Has functions for decoding and encoding `CCLocalLevels.dat` file in Geometry Dash (currently Windows-only)                                                       |
| devmode.js      | Useful functions for developers (such as devmode prompt)                                                                                                         |
| keyboard.js     | Deals with keyboard events, use in other scripts that need keyboard information. It also automatically triggers events, specified in `src/assets/shortcuts.json` |
| level.js        | todo                                                                                                                                                             |
| levelparse.js   | Has functions for decoding and encoding uncompressed GD level data from/to a JS object (in GDExt format)                                                         |
| menus.js        | Has all the UI menus, written as GDExt UI objects (see `ui.js`)                                                                                                  |
| topcanvas.js    | todo                                                                                                                                                             |
| ui.js           | A system developed for rendering UI elements for GDExt.                                                                                                          |
| util.js         | Miscellaneous functions, such as calculating canvas size, showing dialog boxes, etc.                                                                             |
| GDRenderW/      | Contains code for GDRenderW - a web-based GD level renderer, written by @IliasHDZ                                                                                |

## Json Files
Here's a list of all the JSON files (in`src/assets`), as well as info on what they are for:
| Name                       | Function                                                                                                                               |
|----------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| buildtab.json              | Contains info about categories in the "Build" tab, as well as what objects does each category have (currently incomplete, please help) |
| navbar.json                | Data about navbar menus and menu items                                                                                                 |
| obj-align.json             | Data about how to align different objects when building them in build mode (currently incomplete, please help)                         |
| quicktools.json            | Contains info about the default configuration of Quick Tools actions, as well as the info about every quick tools action               |
| shortcuts.json             | Has all the keyboard shortcuts (keys are written as their key codes) linked to an event that they trigger                              |
| spritesheet_preview.json   | todo                                                                                                                                   |
| levelparse/datakeys.json   | Info about key names of a level in `CCLocalLevel.dat` file                                                                             |
| levelparse/objects.json    | Info about special objects (such as portals, orbs, pads, triggers, etc.) and their object IDs                                          |
| levelparse/propids.json    | Info about property names of an object in the level data string                                                                        |
| levelparse/settingids.json | Info about level settings key names in the level data string                                                                           |
| levelparse/songs.json      | Info about official song names in GD                                                                                                   |

# See also
[Getting Started](https://github.com/gdext/editor/wiki/Getting-Started)