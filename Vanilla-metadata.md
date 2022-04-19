The metadata for vanilla chapters is not specified in the map file or a .meta.yaml file. Instead, it is defined through a mixture of hardcoding and XML files. To make it easier to use this metadata in custom maps, it is compiled here in yaml format. You can copy the provided text or whichever subsections of it you need into your map's .meta.yaml as is.

⚠ Unless otherwise noted, this article assumes you are using this information to make a map that you created yourself similar to vanilla in some aspects. If you are editing a copy of a vanilla map, there are other issues that are currently beyond the scope of this article.

⚠ Currently, any metadata in the map file overrides that set in the .meta.yaml (see Everest issue [#438](https://github.com/EverestAPI/Everest/issues/438)). If you have previously used Ahorn's metadata window on your map and now copied the data here into your .meta.yaml, some of it might not appear because data remains in your map file. To fix this, either clear all fields in the Ahorn metadata window and then update (note that some of them automatically fill with default values that have to be deleted) or specify the metadata in Ahorn instead.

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