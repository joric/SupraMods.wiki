Welcome to the SupraMods wiki! Also see [SupraTools](https://github.com/joric/SupraTools/wiki) wiki.

![Screenshot 2025-10-30 050437](https://github.com/user-attachments/assets/41f77ee5-f3f7-4353-a1c1-7febe4bd0132)
<br>_Screenshot_

This is experimental, I worked on BP mods, but Lua is just cleaner. You also would have to package for exact engine version.

## Setup

Tutorial for BP Mods in UE4SS: https://youtu.be/fB3yT85XhVA

* To mark chunks, tick `Generate Chunks` in project settings and `Allow ChunkID Assignments` in Editor settings.
* To package unreference chunks, tick "Cook everything in the project content directory (ignore list of maps below)".
* If material doesn't work (e.g. retainer box mask) try unticking "share material shader code" in project settings.

Currently implements the minimap circular mask clipping material. Uses [Minimap_dev.lua](https://github.com/joric/SupraTools/blob/main/Scripts/Minimap_dev.lua).

The problem is there's no simple clipping material in the available engine resources or in the game. You can't create new materials in runtime and
`/Engine/EngineMaterials/Widget3DPassThrough.Widget3DPassThrough` only has ONE input, we need at least one `Mask` parameter and one `Texture` parameter for the UMG Retainer Box that it uses as a render target.

### Textures

To use in-game textures (e.g. `/SupraAssets/Materials/Icons/Quests/BlueRune.BlueRune`) from mod you have to dummy textures in editor. E.g. create a 1x1 png texture and use it everywere just don't export it. To have paths starting from `/SupraAssets` instead of `/Game` create a plugin (Edit - Plugins - Add - Content Only) and name it `SupraAssets`, then move resources to the plugin folder in the Content Browser.

## Issues

* Does not load material if unused by mod (I have to put BP retainer box on screen first).
