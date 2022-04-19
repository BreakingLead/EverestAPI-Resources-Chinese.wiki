The metadata for vanilla chapters is not specified in the map file or a .meta.yaml file. Instead, it is defined through a mixture of hardcoding and XML files. To make it easier to use this metadata in custom maps, it is compiled here in yaml format. You can copy the provided text or whichever subsections of it you need into your map's .meta.yaml as is.

⚠ Unless otherwise noted, this article assumes you are using this information to make a map that you created yourself similar to vanilla in some aspects. If you are editing a copy of a vanilla map, there are other issues that are currently beyond the scope of this article.

⚠ Currently, any metadata in the map file overrides that set in the .meta.yaml (see Everest issue [#438](https://github.com/EverestAPI/Everest/issues/438)). If you have previously used Ahorn's metadata window on your map and now copied the data here into your .meta.yaml, some of it might not appear because data remains in your map file. To fix this, either specify the metadata in Ahorn instead or clear all the metadata from your map by running `delete!(loadedState.side.data, "meta")` in the Ahorn debug console.

Note: All metadata in the .meta.yaml except for that specified under `Modes` applies to the A side, B side and C side as well. If you want to override any of the other metadata in a B or C side, specify it in Ahorn and tick the "Override A-Side Meta" option. If you want to override any of the data under `Modes` in the B or C side, you can add extra elements to `Modes` like so:
```yaml
#example
Modes:
  - Inventory: Default # A side
    HeartIsEnd: false
  - Inventory: TheSummit # B side
    HeartIsEnd: true
  - Inventory: Farewell # C side
    HeartIsEnd: true
```
# Table of Contents

<details>
<summary>Click to expand Table of Contents</summary>

* [Prologue](#prologue)
* [Forsaken City](#forsaken-city)

</details>

# Prologue
```yaml
Icon: areas/intro
Interlude: true
TitleBaseColor: 383838
TitleAccentColor: 50afae
TitleTextColor: ffffff
IntroType: WalkInRight
Dreaming: false
ColorGrade: none
Wipe: Celeste.CurtainWipe
DarknessAlpha: 0.05
BloomBase: 0.0
BloomStrength: 1.0
Jumpthru: wood # not necessary for custom maps
Modes:
    - AudioState:
        Music: event:/music/lvl0/intro
        Ambience: event:/env/amb/00_prologue
      Inventory: Prologue
      SeekerSlowdown: false
Mountain:
    Idle:
        Position: [ -1.374, 1.224, 7.971 ]
        Target: [ -0.440, 0.499, 6.358 ]
    Select:
        Position: [ -1.390, 0.784, 7.593 ]
        Target: [ -0.052, 0.545, 6.125 ]
    Zoom:
        Position: [ -1.104, 0.661, 7.292 ]
        Target: [ -0.324, 0.565, 5.452 ]
    Cursor: [ -0.880595, 0.8781773, 6.77277 ]
    State: 0
LoadingVignetteText:
    Dialog: "CH0_INTRO"
```

# Forsaken City
```yaml
Icon: areas/city
Interlude: false
# CassetteCheckpointIndex: 2 # specific to the map, automatically determined by Everest
TitleBaseColor: 6c7c81
TitleAccentColor: 2f344b
TitleTextColor: ffffff
IntroType: Jump
Dreaming: false
ColorGrade: none
Wipe: Celeste.AngledWipe
DarknessAlpha: 0.05
BloomBase: 0.0
BloomStrength: 1.0
Jumpthru: wood # not necessary for custom maps
CassetteNoteColor: 33a9ee
CassetteSong: event:/music/cassette/01_forsaken_city
Modes:
  - AudioState:
      Music: event:/music/lvl1/main
      Ambience: event:/env/amb/01_main
    Inventory: Default
    SeekerSlowdown: false
  - AudioState: # B side
      Music: event:/music/remix/01_forsaken_city
      Ambience: event:/env/amb/01_main
    Inventory: Default
    HeartIsEnd: true
    SeekerSlowdown: false
  - AudioState: # C side
      Music: event:/music/remix/01_forsaken_city
      Ambience: event:/env/amb/01_main
    Inventory: Default
    HeartIsEnd: true
    SeekerSlowdown: false
Mountain:
    Idle:
        Position: [ -0.952, 4.218, 9.744 ]
        Target: [ -0.111, 3.393, 8.127 ]
    Select:
        Position: [ -0.052, 1.659, 9.902 ]
        Target: [ 1.110, 1.526, 8.280 ]
    Zoom:
        Position: [ 1.437, 1.896, 7.061 ]
        Target: [ 1.376, 0.881, 5.338 ]
    Cursor: [ 1.319535, 2.07172, 5.113717 ]
    State: 0
CompleteScreen:
    Atlas: "ForsakenCity"
    Scale: 2
    Start: [ -10.0, 2000.0 ]
    Center: [ -10.0, 1200.0 ]
    Offset: [ 0.0, 0.0 ]
    Title:
        ASide: 'AREACOMPLETE_NORMAL'
        BSide: 'AREACOMPLETE_BSIDE'
        CSide: 'AREACOMPLETE_CSIDE'
        FullClear: 'AREACOMPLETE_NORMAL_FULLCLEAR'
    Layers:
      - Type: "layer"
        Images: [ "01" ]
        Position: [ 0.0, 0.0 ]
        Scroll: [ 0.0 ]
        Scale: 2
      - Type: "layer"
        Images: [ "02" ]
        Position: [ -800.0, -700.0 ]
        Scroll: [ 0.02 ]
        Scale: 2
      - Type: "layer"
        Images: [ "03" ]
        Position: [ -800.0, -700.0 ]
        Scroll: [ 0.03 ]
        Scale: 2
      - Type: "layer"
        Images: [ "04" ]
        Position: [ -800.0, -700.0 ]
        Scroll: [ 0.04 ]
        Scale: 2
      - Type: "layer"
        Images: [ "05" ]
        Position: [ -800.0, -700.0 ]
        Scroll: [ 0.05 ]
        Scale: 2
      - Type: "layer"
        Images: [ "snow-back" ]
        Position: [ -920.0, -720.0 ]
        Scroll: [ 0.06 ]
        Scale: 2
      - Type: "layer"
        Images: [ "06" ]
        Position: [ -800.0, -700.0 ]
        Scroll: [ 0.07 ]
        Scale: 2
      - Type: "ui"
        Scroll: [ 0.62 ]
      - Type: "layer"
        Images: [ "07" ]
        Position: [ -800.0, -700.0 ]
        Scroll: [ 0.08 ]
        Scale: 2
      - Type: "layer"
        Images: [ "08a" ]
        Position: [ -800.0, -700.0 ]
        Scroll: [ 0.10 ]
        Scale: 2
      - Type: "layer"
        Images: [ "08b" ]
        Position: [ -800.0, -700.0 ]
        Scroll: [ 0.10 ]
        Scale: 2
      - Type: "layer"
        Images: [ "09" ]
        Position: [ -920.0, -720.0 ]
        Scroll: [ 0.10 ]
      - Type: "layer"
        Images: [ "10" ]
        Position: [ -920.0, -720.0 ]
        Scroll: [ 0.10 ]
      - Type: "layer"
        Images: [ "snow-front" ]
        Position: [ -920.0, -720.0 ]
        Scroll: [ 0.12 ]
        Scale: 2
      - Type: "layer"
        Images: [ "11" ]
        Position: [ -800.0, -520.0 ]
        Scroll: [ 0.14 ]
        Scale: 2
```