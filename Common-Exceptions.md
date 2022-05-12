**UNDER CONSTRUCTION**

# Installing Everest

**Under Construction**

In general, make sure that your Celeste and Olympus are up-to-date (you may have to update Olympus through its configuration menu even directly after installing it), and that you've run Celeste at least once before installing Everest.

If that doesn't work, try verifying your game files or reinstalling Celeste, then reinstalling Everest.

## `System.Exception: Unsupported version of Celeste`

You need to have Celeste 1.4.0.0, obtained from an official source, in order to install Everest.

# Running Celeste

In general, make sure that your mods, Everest, and Olympus are up to date.

## `System.OutOfMemoryException`

This means Celeste is running out of memory; try disabling any large mods you have (usually these are map packs).
Note that on Windows with the XNA game engine, Celeste is a 32-bit application, so only has 4GB available; using the [FNA version](https://github.com/EverestAPI/Resources/wiki/FAQ#user-content-pc) may help with this.

## `System.NullReferenceException`

This error means that something wasn't initialised properly, and has a variety of causes.

### When loading a save

Currently, Viv's Helper causes Celeste to crash when you try to load into a save that's loaded into a map that's loaded (a state produced by using the Save and Quit from a map, then later disabling it).
Either disable Viv's Helper and load the save, or reenable the mod the map is from.

### When alt-tabbing to/from Celeste

It seems that Celeste sometimes crashes when its resolution changes while fullscreen, which happens when switching focus.
You can try switching to the [FNA version](https://github.com/EverestAPI/Resources/wiki/FAQ#user-content-pc) of the game fixes this due to different fullscreen behaviour.

### Mentioning `at Celeste.Parallax..ctor`

This is because a styleground texture is missing; make sure all required mods are installed, and if it's your map that the styleground is attached to, that it points to a valid png image file.

### When leaving a room that has a Theo Crystal in it

There is a vanilla crash when leaving a Theo room in directions other than rightwards; using an Extended Variants crystal instead avoids the crash.

## `System.Exception: FMOD Failed`

This indicates a problem with FMOD, the game's audio software.

- Try turning off FMOD Live Update at the top of Mod Options if it is on;
- Restart your computer, and unplug and plug back in any external audio devices;
- If the error type is `ERR_OUTPUT_INIT`, you may need to update your audio drivers.
