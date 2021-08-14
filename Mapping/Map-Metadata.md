# What is Map Metadata?
Map metadata is information that defines how some level-wide characteristics should be configured. This is primarily split up into two parts - the Metadata menu in Ahorn, and the meta.yaml file for each map. The Ahorn window is relatively self explanatory, and can be found under `Map > Metadata`. The meta.yaml file is more complex, and is where you define information like the endscreen a level uses, or what the overworld should look like.

# Setting up a meta.yaml file
To set up a meta.yaml file, either create a blank mapname.meta.yaml, or grab one from the example mod. From there, navigate to your Maps folder and paste it in. Note the mapname part of the filename - this is how Everest knows what map it should apply the data to, and should be identical to the name for your .bin file.

ℹ️ Note that meta.yaml changes aren't hot reloaded, so if you want to check any changes you make, you'll need to restart Celeste.

# Table Of Contents

*   [Map Name](#map-name)
*   [Heart Text](#heart-text)
*   [Map Banner](#map-banner)
*   [Map Icon](#map-icon)
*   [Map Icon Scarf](#map-icon-scarf)
*   [Chapter Card](#chapter-card)
*   [Checkpoint Images](#checkpoint-images)
*   [Postcards](#postcards)
*   [Loading Vignette](#loading-vignette)
*   [Overriding Metadata](#overriding-metadata)

</div>

## Map Name

First, you have to ensure your map follows the [mod structure](Mod-Structure).
In particular, your map bin should be in `Mods/yourmodname/Maps/yournickname/campaignname/mapname.bin`.

You should now create the file `Mods/yourmodname/Dialog/English.txt` and paste in the following:
```
yournickname_campaignname= Campaign Name
yournickname_campaignname_mapname= Map Name
```
It also works to define checkpoint names:
```
yournickname_campaignname_mapname_roomname= CheckpointName
```
As a general rule, if you see `{blah_blah}` in the game, and you want it to display `some text` instead,
you need to add this in your English.txt:
```
blah_blah= some text
```

(If you feel like translating your map name in other languages, you can create other files in the Dialog directory, for example `French.txt`.
All non-existing languages will fall back to English.)

## Heart Text
To specify the text that appears when collecting a heart in your map, head back to your English.txt and add the following line below the ones denoting your map name.

```
poem_yournickname_campaigname_mapname_mapside= HeartText
```

Replace the nickname and campaign name as you did above, the mapname with your maps .bin name minus the extension, and the mapside with either A, B, or C, before entering the text you want to display to the right, and then saving and reloading your map. 

Do also note that if you want your level to end upon collecting the heart you'll need to navigate to the Map > Metadata > Mode section in Ahorn and toggle End Level on Heart.

## Map Banner
You can define the base and accent colours for your maps banner in Ahorn, in the "Title Banner Colour" and "Title Accent Colour" fields respectively, inside the Map > Metadata menu. If you don't specify a colour, it will default to grey

## Map Icon

You can define the map icon in Ahorn, in the "Title Banner Icon" field of the Map > Metadata menu.
The banners for the base levels are:

*   areas/intro
*   areas/city
*   areas/oldsite
*   areas/resort
*   areas/cliffside
*   areas/temple
*   areas/reflection
*   areas/summit
*   areas/core
*   areas/farewell

You can see them in the graphics dump (check the [Useful Links](Useful-links) page).

If you want to use a custom icon, place it in `Mods/yourmodname/Graphics/Atlases/Gui/areas/yournickname/campaignname/mymapicon.png` (and `mymapicon_back.png` for the icon's back), then use `areas/yournickname/campaignname/mymapicon` as the map's icon.

## Map Icon Scarf

You can change the scarf that appears behind your map's icon by placing the texture for it in a folder that matches your campaign/map's path.

If your map is in `Mods/yourmod/Maps/foldername/mapname.bin`:
- if you want a scarf specific to your campaign, drop it in `Mods/yourmod/Graphics/Atlases/Gui/areas/foldername/hover.png` 
- if you want a scarf specific to one of your maps, drop it in `Mods/yourmod/Graphics/Atlases/Gui/areas/foldername/mapname_hover.png`

You will find the vanilla scarf in the graphics dump (check the [Useful Links](Useful-links) page), in `Graphics/Atlases/Gui/areas/hover.png`.

## Chapter Card

You can change the chapter card (the card that shows up when your chapter is selected, showing collected berries, deaths, etc):

![image](https://cdn.discordapp.com/attachments/445236692136230943/749300899813261392/unknown.png)

If your map is in `Mods/yourmod/Maps/foldername/mapname.bin`:
- if you want a chapter card specific to your campaign, drop the textures in `Mods/yourmod/Graphics/Atlases/Gui/areaselect/foldername/card.png`, `cardtop.png`, `card_golden.png` and `cardtop_golden.png`.
- if you want a chapter card specific to one of your maps, drop the textures in `Mods/yourmod/Graphics/Atlases/Gui/areaselect/foldername/mapname_card.png`, `mapname_cardtop.png`, `mapname_card_golden.png` and `mapname_cardtop_golden.png`.

Here is an example setup for a map in `Mods/CardTestMod/Maps/SSM24/cardtest/test2.bin`, for both the campaign and the map itself:

![image](https://cdn.discordapp.com/attachments/429775439423209472/748488914138038282/unknown.png)

You will find the vanilla chapter card in the graphics dump (check the [Useful Links](Useful-links) page), in `Graphics/Atlases/Gui/areaselect`.

## Checkpoint Images

First you need to mask your checkpoint images to look like vanilla ones: [follow the instructions to do that here](Mapping-FAQ#how-do-i-add-a-checkpoint-mask-onto-my-custom-checkpoints).

Then, if your map is in Mods/yourmodname/Maps/**mapfolder/mapname**.bin, you should drop your checkpoint images to this location for them to work:

Mods/yourmodname/Graphics/Atlases/Checkpoints/**mapfolder/mapname**/side/roomname.png

Replace `side` with A, B or C, and `roomname` with the name of the room the checkpoint is in, or `start` for the starting checkpoint.

## Postcards

Postcards will appear whenever you start a level, and display a short snippet of text.

To customize them, head back to your English.txt and paste in
```
yournickname_campaignname_mapname_postcard= YourTextHere
```
What the example text corresponds to and what to replace it with is documented above.

## Loading Vignette

A loading vignette is displayed when a level is selected, similarly to the Intro, Summit, and Core chapters.

To display an image, use the same structure as a Chapter Complete Screen, but replace `CompleteScreen` with `LoadingVignetteScreen`.

To display text, add the following and replace `Dialog_ID_Here` with your maps Dialog ID:

```yaml
LoadingVignetteText:
    Dialog: "Dialog_ID_Here"
```

Note that only one of these can be used for each level.

# Overriding Metadata

By default, the map metadata for the A-side is also used for the B and C-Sides. Some metadata can be overridden by checking `OverrideASideMeta` in the B/C side metadata.

A semi-comprehensive list of the features that can be overridden is as follows:
- IntroType
- Dreaming
- ColorGrade
- DarknessAlpha
- BloomBase
- BloomStrength
- CoreMode


_If any of this information is incorrect, feel free to correct it and to shout at max480 on Discord._