Welcome to the SupraMods wiki! Also see [SupraTools](https://github.com/joric/SupraTools/wiki) wiki.

![Screenshot 2025-10-30 050437](https://github.com/user-attachments/assets/41f77ee5-f3f7-4353-a1c1-7febe4bd0132)
<br>_Screenshot_

This is experimental, I worked on BP mods, but Lua is just cleaner. You also would have to package for exact engine version.

* Currently implements the minimap circular mask clipping material. Uses [Minimap_dev.lua](https://github.com/joric/SupraTools/blob/main/Scripts/Minimap_dev.lua).

The problem is that we NEED a material for the circular mask. You can't create new materials in Lua runtime and
`/Engine/EngineMaterials/Widget3DPassThrough.Widget3DPassThrough` only has ONE input, we need at least one `Mask` parameter and one `Texture` parameter for the UMG Retainer Box that it uses as a render target, so we have to create a custom material.

Apparently the game does not compile material if it is unused in the mod. So you create a Retainer Box with `Visibility: Hidden`, assign the clipping material to it, spawn it in `PostBeginPlay`, then it works. May be a Retainer Box issue. Unticking `Share material shader code` does not help.

## Setup

### Video

From https://docs.ue4ss.com/dev/feature-overview/blueprint-modloader.html

[![](http://i3.ytimg.com/vi/fB3yT85XhVA/hqdefault.jpg)](https://youtu.be/fB3yT85XhVA)

_UE4SS BP system is based on RussellJ's, this tutorial video is applicable for creating a blueprint mod for UE4SS._

### Steps

1. Create folder `Mods/<ModName>` in the content folder. Create actor blueprint `ModActor` in this folder.
2. Add `PreBeginPlay` and `PostBeginPlay` custom actions for the `ModActor`. Use `CreateWidget` in `PostBeginPlay`.
3. Tick `Generate Chunks` in project settings, tick `Allow ChunkID Assignments` in Editor settings.
4. Select assets you want to export, then `Asset Actions...` - `Assign to Chunk...` (I use 69 for all assets).
5. Package project, copy *69 pak/ucas/utoc to the `LogicMods` UE4SS folder, run the game.

### Tips

* To package unreference chunks, tick "Cook everything in the project content directory (ignore list of maps below)".
* If material doesn't work (e.g. retainer box mask) try unticking "share material shader code" in project settings.

### Resources

To use in-game textures (e.g. `/SupraAssets/Materials/Icons/Quests/BlueRune.BlueRune`) from mod you have to dummy textures in editor. E.g. create a 1x1 png texture and make multiple copies of it under game paths, just don't export it. To have paths starting from `/SupraAssets` instead of `/Game` create a plugin (Edit - Plugins - Add - Content Only) and name it `SupraAssets`, then move textures to the plugin folder in the Content Browser. Same goes for the materials and other resources.

