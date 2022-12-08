# Welcome to the [Everest:link:](https://everestapi.github.io) Wiki!

Come say hi on the [Celeste Discord:link:](https://discord.gg/6qjaePQ), and tell us what you're working on!

Make sure to **check out the sidebar on the right** for a list of community-written guides, tutorials, and reference pages.

## Frequently Asked Questions
- [Playing Mods](FAQ#playing-mods)
- [Making Maps](FAQ#making-maps)
- [Making Code Mods](FAQ#making-code-mods)

If you run into issues while playing with Everest, make sure to read the [Common Crashes](common-crashes) page to see if a fix has been provided.

If you're having trouble *installing* Everest, check the [Install Issues](Everest-Install-Issues) page instead.

## The Essentials:
- [Frequently Asked Questions](FAQ).
- [How to use mods on PC:link:](https://everestapi.github.io/#installing-everest).
- [How to make a map](FAQ#making-maps) ([additional guide](Mapping-on-PC)).
- [How to make a texture pack/skin mod](Texture-Packs).
- [How to modify the game's code](Making-Code-Mods).
- [How to package your mod for release](Mod-Structure).
- [How to add custom audio](Adding-Custom-Audio).
- [What does Debug Mode do?](Debug-Mode)

## [Other Useful Links](Useful-Links)

## Contributing

We are always looking for people to help contribute to this wiki!

Feel free to add Tutorials, reference guides, or anything else you might think is needed.
After adding a page, please add it to the Sidebar under the relevant category, or add a new category if necessary.

Where possible, we are trying to update old pages and create new pages following the system described [here:link:](https://documentation.divio.com/).

If you want to modify this wiki using git, follow the instructions [here:link:](https://gist.github.com/subfuzion/0d3f19c4f780a7d75ba2), [bundle:link:](https://git-scm.com/docs/git-bundle) your changes and ping an Everest Team member to get them added.  
If you plan on moving or renaming files, please use [`git filter-repo --path-rename`:link:](https://github.com/newren/git-filter-repo) to change their paths in history. GitHub wikis cannot handle renamed files. For prominent pages that may be linked to often, keep the original page with a link to the renamed one.  
Note that all relative links to other wiki pages should be treated as if all files are in the same folder.

If you are working on a page, add it to the [In Progress](#in-progress) section of this article.

For any questions, join the celeste [Discord:link:](https://discord.gg/6qjaePQ) and ask under #modding_help

## In Progress

- Ouis
- Celeste Reference
- Monocle Reference

## Undocumented Features

This is a compilation of as-yet undocumented Everest features.  
It's purpose is to serve as a place to check if a feature exists, and as a to-do list for future documentation.  
Links to relevant source-code, commits, or PRs should be included.

### MapData Processor
https://github.com/EverestAPI/Everest/blob/dev/Celeste.Mod.mm/Mod/Module/EverestMapDataProcessor.cs

### EverestModuleSettings SubMenus
https://github.com/EverestAPI/Everest/pull/325  
(should be added to the [Mod Settings](Mod-Settings) page)

### CustomTextVignette Improvements
https://github.com/EverestAPI/Everest/pull/531

### Unpause Everest Event
https://github.com/EverestAPI/Everest/pull/558  
(should be added to the [Everest Events](Everest-Events) page)