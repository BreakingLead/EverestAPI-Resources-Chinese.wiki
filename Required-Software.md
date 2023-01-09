These are the required and recommended software for creating mods for Celeste.

# Table of Contents

<details>
<summary>Click to expand Table of Contents</summary>

  * [General](#general-software)
  * [Custom Maps](#custom-maps)
  * [Texture Packs](#texture-packs)
  * [Code Mods](#code-mods)

</details>

# General Software
- A copy of [Celeste:link:](https://www.celestegame.com/) from Steam, itch.io, or Epic Games.
- [Everest:link:](https://everestapi.github.io) for loading and playing custom maps and other mods.
- Any text editor
- Any program that can create `.zip` archive files ([7zip:link:](http://7-zip.org/) is a free and reliable option).

:warning: Copies obtained from the Microsoft Store or XBox Game Pass cannot be modded. This is due to a number of reasons as described [here:link:](https://discord.com/channels/403698615446536203/683777712115941407/774671383828496514)(*Discord message link*).  
:warning: Console versions cannot currently be modded, although the Nintendo Switch [has been modded in the past](Nintendo-Switch-Modding).  
:warning: *We are unable to support pirated copies of Celeste due to not knowing what modifications may have already been made to the game. You are unlikely to get help fixing your copy if it does not work.*


# Custom Maps
- [Lönn:link:](https://github.com/CelestialCartographers/Loenn) for creating maps.
- (*Optional*) [FMOD Studio **Version 1**:link:](http://studio.fmod.com/download#fmodstudio) for adding custom music.
- (*Optional*) Any art program suitable for pixel art ([LibreSprite:link:](https://libresprite.github.io) is a good free option).

# Texture Packs
- The [Vanilla Graphics Dump:link:](https://drive.google.com/file/d/1ITwCI2uJ7YflAG0OwBR4uOUEJBjwTCet/view) to use as a reference for textures and their locations.
- Any art program suitable for pixel art ([LibreSprite:link:](https://libresprite.github.io) is a good free option).
- (*Optional*) [FMOD Studio **Version 1**:link:](http://studio.fmod.com/download#fmodstudio) for replacing music and sound effects.
- (*Optional*) Any art program suitable for high-resolution art ([GIMP](https://www.gimp.org/) or [Krita](https://krita.org/en/) are free options) for drawing UI elements.

# Code Mods
- Visual Studio 2015 or newer or another IDE with C# language support, or the cross-platform [dotnet cli:link:](https://docs.microsoft.com/en-us/dotnet/core/tools/). 
- You need to have the .NET Framework >=4.5.2 targeting pack installed. If you are using Visual Studio 2022 (latest), either install the [.NET Framework 4.5.2 Targeting Pack](https://www.microsoft.com/en-us/download/details.aspx?id=42637) manually or install the .NET Framework 4.6 targeting pack and make your library target that instead (if you are using a template, this may require manually editing the `TargetFramework` in your .csproj file).
