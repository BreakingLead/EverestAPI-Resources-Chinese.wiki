# What is map metadata
Map metadata is information that defines how some level-wide characteristics should be configured. This is primarily split up into two parts - the Metadata menu in Ahorn, and the meta.yaml file for each map. The Ahorn window is relatively self explanatory, and can be found under `Map > Metadata`. The meta.yaml file is more complex, and is where you define information like the endscreen a level uses, or what the overworld should look like.

# Setting up a meta.yaml file
To set up a meta.yaml file, either create a blank mapname.meta.yaml, or grab one from the example mod. From there, navigate to your Maps folder and paste it in. Note the mapname part of the filename - this is how Everest knows what map it should apply the data to, and should be identical to the name for your .bin file.

ℹ️ Note that meta.yaml changes aren't hot reloaded, so if you want to check any changes you make, you'll need to restart Celeste.

## Table Of Contents
<details>
<summary>Click to expand Table of Contents</summary>

*   [Overworld](#overworld)
    *   [Map Name](#map-name)
    *   [Heart Text](#heart-text)
    *   [Map Banner](#map-banner)
    *   [Map Icon](#map-icon)
    *   [Map Icon Scarf](#map-icon-scarf)
    *   [Chapter Card](#chapter-card)
    *   [Checkpoint Images](#checkpoint-images)
    *   [Postcards](#postcards)
    *   [Loading Vignette](#loading-vignette)
*   [Chapter Complete Screen](#chapter-complete-screen)
    * [Graphics](#graphics)
    * [Title](#title)
    * [Music](#music)
*   [Customizing the Overworld](#customizing-the-overworld)
    * [Map Position on the Mountain](#map-position-on-the-mountain)
    * [Disabling the Snow](#disabling-the-snow)
    * [Colors and Tinting](#colors-and-tinting)
    * [Custom Textures](#custom-textures)
    * [Mountain/Moon Models](#mountainmoon-models)
    * [Background Music and Ambience](#background-music-and-ambience)
*   [Overriding Metadata](#overriding-metadata)

</details>

</div>

## Overworld

### Map Name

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

### Heart Text
To specify the text that appears when collecting a heart in your map, head back to your English.txt and add the following line below the ones denoting your map name.

```
poem_yournickname_campaigname_mapname_mapside= HeartText
```

Replace the nickname and campaign name as you did above, the mapname with your maps .bin name minus the extension, and the mapside with either A, B, or C, before entering the text you want to display to the right, and then saving and reloading your map. 

Do also note that if you want your level to end upon collecting the heart you'll need to navigate to the Map > Metadata > Mode section in Ahorn and toggle End Level on Heart.

### Map Banner
You can define the base and accent colours for your maps banner in Ahorn, in the "Title Banner Colour" and "Title Accent Colour" fields respectively, inside the Map > Metadata menu. If you don't specify a colour, it will default to grey

### Map Icon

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

### Map Icon Scarf

You can change the scarf that appears behind your map's icon by placing the texture for it in a folder that matches your campaign/map's path.

If your map is in `Mods/yourmod/Maps/foldername/mapname.bin`:
- if you want a scarf specific to your campaign, drop it in `Mods/yourmod/Graphics/Atlases/Gui/areas/foldername/hover.png` 
- if you want a scarf specific to one of your maps, drop it in `Mods/yourmod/Graphics/Atlases/Gui/areas/foldername/mapname_hover.png`

You will find the vanilla scarf in the graphics dump (check the [Useful Links](Useful-links) page), in `Graphics/Atlases/Gui/areas/hover.png`.

### Chapter Card

You can change the chapter card (the card that shows up when your chapter is selected, showing collected berries, deaths, etc):

![image](https://cdn.discordapp.com/attachments/445236692136230943/749300899813261392/unknown.png)

If your map is in `Mods/yourmod/Maps/foldername/mapname.bin`:
- if you want a chapter card specific to your campaign, drop the textures in `Mods/yourmod/Graphics/Atlases/Gui/areaselect/foldername/card.png`, `cardtop.png`, `card_golden.png` and `cardtop_golden.png`.
- if you want a chapter card specific to one of your maps, drop the textures in `Mods/yourmod/Graphics/Atlases/Gui/areaselect/foldername/mapname_card.png`, `mapname_cardtop.png`, `mapname_card_golden.png` and `mapname_cardtop_golden.png`.

Here is an example setup for a map in `Mods/CardTestMod/Maps/SSM24/cardtest/test2.bin`, for both the campaign and the map itself:

![image](https://cdn.discordapp.com/attachments/429775439423209472/748488914138038282/unknown.png)

You will find the vanilla chapter card in the graphics dump (check the [Useful Links](Useful-links) page), in `Graphics/Atlases/Gui/areaselect`.

### Checkpoint Images

First you need to mask your checkpoint images to look like vanilla ones: [follow the instructions to do that here](Mapping-FAQ#how-do-i-add-a-checkpoint-mask-onto-my-custom-checkpoints).

Then, if your map is in Mods/yourmodname/Maps/**mapfolder/mapname**.bin, you should drop your checkpoint images to this location for them to work:

Mods/yourmodname/Graphics/Atlases/Checkpoints/**mapfolder/mapname**/side/roomname.png

Replace `side` with A, B or C, and `roomname` with the name of the room the checkpoint is in, or `start` for the starting checkpoint.

### Postcards

Postcards will appear whenever you start a level, and display a short snippet of text.

To customize them, head back to your English.txt and paste in
```
yournickname_campaignname_mapname_postcard= YourTextHere
```
What the example text corresponds to and what to replace it with is documented above.

### Loading Vignette

A loading vignette is displayed when a level is selected, similarly to the Intro, Summit, and Core chapters.

To display an image, use the same structure as a Chapter Complete Screen, but replace `CompleteScreen` with `LoadingVignetteScreen`.

To display text, add the following and replace `Dialog_ID_Here` with your maps Dialog ID:

```yaml
LoadingVignetteText:
    Dialog: "Dialog_ID_Here"
```

Note that only one of these can be used for each level.

## Chapter Complete Screen

### Graphics

The image displayed on the chapter complete screen is also defined in the meta.yaml file (see the top of this page to set one up).
To set up a static image as an endscreen, add something like this:

```yaml
CompleteScreen:
    Atlas: "Endscreens/yournickname/campaignname"
    Start: [ 0.0, 0.0 ]
    Center: [ 0.0, 0.0 ]
    Offset: [ 0.0, 0.0 ]
    Layers:
      - Type: "layer"
        Images: [ "mapname" ]
        Position: [ 0.0, 0.0 ]
        Scroll: [ 0.0 ]
      - Type: "ui" # delete this line if you don't want the "Chapter Complete" text to appear
```

Here, the endscreen will be loaded from `Mods/yourmodname/Graphics/Atlases/Endscreens/yournickname/campaignname/mapname.png`.
If your chapter complete screen is an image taking up the whole screen, its size should be 1920x1080px.

Putting multiple images in `Images` will create an animation:
```yaml
    Layers:
      - Type: "layer"
        Images: [ "mapname1", "mapname2", "mapname3" ]
        Position: [ 0.0, 0.0 ]
        Scroll: [ 0.0 ]
        FrameRate: 6 # FPS
```

To create an parallax animation like vanilla endscreens, you can specify multiple layers and give them different `Position` and `Scroll` values:
```yaml
    Layers:
      - Type: "layer"
        Images: [ "00" ]
        Position: [ -75.0, -60.0 ]
        Scroll: [ 0.0 ]
      - Type: "layer"
        Images: [ "01" ]
        Position: [ -75.0, -60.0 ]
        Scroll: [ 0.1 ]
      - Type: "layer"
        Images: [ "02" ]
        Position: [ -75.0, -60.0 ]
        Scroll: [ 0.2 ]
      - Type: "layer"
        Images: [ "03" ]
        Position: [ -75.0, -60.0 ]
        Scroll: [ 0.3 ]
        Alpha: 0.5 # make this layer 50% transparent
```

`Position` controls the position of the layer, and `Scroll` how much it scrolls when the chapter complete screen appears.

### Title

You can make custom title text shown on the Chapter Complete screen without editing image anymore, with this configuration in your meta.yaml (here with default values):

```yaml
CompleteScreen:
    Title:
        ASide: 'AREACOMPLETE_NORMAL' # A-side complete ("Chapter Complete")
        BSide: 'AREACOMPLETE_BSIDE' # B-side complete ("B-Side Complete")
        CSide: 'AREACOMPLETE_CSIDE' # C-side complete ("C-Side Complete")
        FullClear: 'AREACOMPLETE_NORMAL_FULLCLEAR' # A-side full clear ("Chapter Clear")
    Layers:
      - Type: 'ui' # don't forget to add this line for your text to appear
```

You can replace the Dialogue IDs to your custom ones. If an item is omitted, it will automatically fallback to default value.

Here is an example usage and preview to display "D-Side Complete" on vanilla Chapter 2 endscreen after completing A-side:

![image](https://user-images.githubusercontent.com/7558201/102515332-96a58980-40c8-11eb-86a0-6fa696d846c0.png)

In meta.yaml file:

```yaml
CompleteScreen:
    Atlas: 'OldSite'
    Start: [0.0, 1050.0]
    Center: [0.0, 250.0]
    Offset: [-108.0, 0.0]
    Title:
        ASide: 'WEGFan_CompleteScreenTest_Endscreen_A_Side'
    Layers:
      - Type: 'layer'
        Images: ['00']
        Position: [0.0, 0.0]
        Scroll: [0]
      - Type: 'layer'
        Images: ['01']
        Position: [0.0, 0.0]
        Scroll: [0.02]
      - Type: 'layer'
        Images: ['02']
        Position: [0.0, 0.0]
        Scroll: [0.04]
      - Type: 'layer'
        Images: ['03']
        Position: [0.0, 0.0]
        Scroll: [0.06]
      - Type: 'layer'
        Images: ['04']
        Position: [0.0, 0.0]
        Scroll: [0.10]
      - Type: 'layer'
        Images: ['05']
        Position: [0.0, 0.0]
        Scroll: [0.10]
      - Type: 'layer'
        Images: ['06']
        Position: [0.0, -20.0]
        Scroll: [0.11]
      - Type: 'layer'
        Images: ['07']
        Position: [0.0, 0.0]
        Scroll: [0.12]
      - Type: 'ui'
      - Type: 'layer'
        Images: ['08']
        Position: [0.0, -680.0]
        Scroll: [0.13]
      - Type: 'layer'
        Images: ['09']
        Position: [0.0, 0.0]
        Scroll: [0.13]
      - Type: 'layer'
        Images: ['10']
        Position: [0.0, -680.0]
        Scroll: [0.15]
```

In your dialog file:

```text
WEGFan_CompleteScreenTest_Endscreen_A_Side= D-Side Complete
```

### Music

You can make custom music play on the Chapter Complete screen, with this configuration in your meta.yaml (here with default values):

```yaml
CompleteScreen:
    MusicBySide:
      - event:/music/menu/complete_area # A-side
      - event:/music/menu/complete_bside # B-side
      - event:/music/menu/complete_bside # C-side
```

The 3 items in the list correspond to the 3 sides. You don't need to specify 3 elements if you have 1 or 2 sides.

If you want your endscreen to use the same music as the chapter 7 endscreen, use `event:/music/menu/complete_summit`.

To make your own, [import your music in FMOD](Audio:-How-Tos). The music will start playing as soon as the "snow falling" animation will start. When the chapter complete screen appears, the `end` audio param will be set to 1. You can use this to make your music synchronize with the endscreen.

## Overriding Metadata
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