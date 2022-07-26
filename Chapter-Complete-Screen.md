This page details how to customise the chapter complete screen for your map. Note that you will need a meta.yaml file - see the Map Metadata page to set one up.

# Table of Contents

* [Graphics](#graphics)
* [Title](#title)
* [Music](#music)

</div>

## Graphics

To set up a static image as an endscreen, add something like this to the meta.yaml:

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
Adding `Loop: false` to an animated layer will prevent the animation from looping and make it stop on the final frame instead (requires Everest version 3473 or newer).

To create a parallax animation like vanilla endscreens, you can specify multiple layers and give them different `Position` and `Scroll` values:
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

## Title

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

## Music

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
