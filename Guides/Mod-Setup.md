# Setting up a Mod

## [Required Software](Required-Software)

## Mod Setup
After installing Everest, open the folder on your computer where Celeste is installed. This page has some information on how to find it if you are unsure: <https://www.pcgamingwiki.com/wiki/Glossary:Game_data#Installation_folder>

You should find a folder there called `Mods`. This is where your mod will need to be in order for Everest to find it.

Inside the `Mods` folder, create a new folder for your mod with a unique name.  
**:information_source: For the purposes of this tutorial, the placeholder "MyExampleMod" will be used for the name of the mod.**


Create a text file, then rename it to `everest.yaml`. Ensure that there is not an additional `.txt` extension by enabling file extensions the File Explorer:
![hide file extensions](https://cdn.discordapp.com/attachments/445236692136230943/709705613692895302/windows_10_file_name_extensions_checkbox.png)

Open the `everest.yaml` file in a text editor. There may be a warning that the file does not have an associated editor, select any text editor to use.

This file will be used to tell Everest the name and version of the mod, as well as what additional mods are required by it. It should look something like this:

```yaml
- Name: MyExampleMod
  Version: 1.0.0
  Dependencies:
  - Name: Everest
    Version: 1.3471.0
```

**All mods must include Everest as a dependency.** Adding more mods as dependencies is as simple as adding more entries under the Everest dependency:

```yaml
- Name: MyExampleMod
  Version: 1.0.0
  Dependencies:
  - Name: Everest
    Version: 1.3471.0
  - Name: SomeOtherMod
    Version: 2.4.7
```