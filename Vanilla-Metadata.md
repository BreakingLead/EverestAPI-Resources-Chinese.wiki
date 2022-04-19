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