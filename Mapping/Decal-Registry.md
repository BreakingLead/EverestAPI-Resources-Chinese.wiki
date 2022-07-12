Some decals in the game have hardcoded properties which cannot be replicated normally with custom decals. This is where the **Decal Registry** is useful.

To start using it, first create a `DecalRegistry.xml` file in your Mod's root (next to the everest.yaml). An example file:
```xml
<decals>
	<decal path="frosttemple/icegrass/grass_a">
		<banner amplitude="2" sliceSize="1" speed="2" sliceSinIncrement="0.05" easeDown="false" offset="-2" />
	</decal>
</decals>
```
You can add as many `<decal>`s as you want. The `path` attribute of `<decal>`s is the path to your decal sprite relative to `Graphics/Atlases/Gameplay/decals/`. 

Position attributes, e.g. `x`, `y`, `offsetX`, and `offsetY`, are relative to the center of the decal.

Inside of a `<decal>`, you can specify as many properties as you want, although not all of them are compatible with each other. While other mods can extend this, Everest currently supports these properties:
* `<banner>`: Attributes: `amplitude(float), sliceSize(int), speed(float), sliceSinIncrement(float), easeDown(bool), offset(float)` - Used for grass for example, makes the decal wobble left/right.
* `<floaty>`: No Attributes - Makes the decal floaty.
* `<smoke>`: Attributes: `inbg(bool), offsetX(float), offsetY(float)` - Makes the decal create smoke
* `<parallax>`: Attributes: `amount(float)` - Adds parallax to the decal
* `<depth>`: Attributes: `value(int)` - Sets the Depth of the decal, useful for making decals show up in front/behind specific objects

<details>
<summary>Click to expand Table of Depths</summary>

	BGTerrain = 10000
	BGMirrors = 9500
	BGDecals = 9000
	BGParticles = 8000
	SolidsBelow = 5000
	Below = 2000
	NPCs = 1000
	TheoCrystal = 100
	Player = 0
	Dust = -50
	Pickups = -100
	Seeker = -200
	Particles = -8000
	Above = -8500
	Solids = -9000
	FGTerrain = -10000
	FGDecals = -10500
	DreamBlocks = -11000
	CrystalSpinners = -11500
	PlayerDreamDashing = -12000
	Enemy = -12500
	FakeWalls = -13000
	FGParticles = -50000
	Top = -1000000
	FormationSequences = -2000000
</details>

* `<animationSpeed>`: Attributes: `value(int)` - Sets the animation speed of the decal, in frames per second (default is 12)
* `<sound>`: Attributes: `event(string)` - Makes the decal play the sound specified in the `event` attribute
* `<bloom>`: Attributes: `offsetX(float), offsetY(float), alpha(float), radius(float)` - Adds bloom to the decal
* `<coreSwap>`: Attributes:
  * `coldPath`: The path to the sprite to use when the room is in cold core mode
  * `hotPath`: The path to the sprite to use when the room is in hot core mode
* `<mirror>`: Attributes: `keepOffsetsClose(bool)` - Makes the reflection offset look slightly closer to the player.
  * To make the decal reflective, create a folder named `mirrormasks` on the same level as your `decals` folder, and create all the subfolders corresponding to the decal's original file path. Create a texture file with the same name as the original decal in this path (for example, `decals/modname/mytexture.png` will have a corresponding `mirrormasks/modname/mytexture.png` texture file).  
The red channel controls the horizontal offset of the reflection, and the green channel controls the vertical offset (the blue channel is unused). So 255 red and 255 green makes it the closest to the player, 0 red and 255 green makes it furthest horizontally, 255 red and 0 green makes it furthest vertically, and 0 red and 0 green makes it the furthest in both axis. Transparent pixels do not cast reflections.
* `<solid>`: Attributes: `x(float)`, `y(float)`, `width(float)`, `height(float)`, `index(int)`, `blockWaterfalls(bool)`, `safe(bool)` - Adds a solid block relative to this decal
  * `index`: the SoundSurfaceIndex to use for the solid.
  * `safe`: whether or not berries will collect on this surface. Requires Everest version 3442 or higher (dev)
  * <u>Note</u>: you can apply multiple `<solid>` tags to a single `<decal>`.
* `<staticMover>`: Attributes: `x(int)`, `y(int)`, `width(int)`, `height(int)` - Attaches this decal to solid entities within the relative collision box described by the attributes
  * Not guaranteed to work with other properties.
* `<scared>`: Attributes:
  * `range(int)`, `hideRange(int)`, `showRange(int)`: The distance from the player (in pixels) at which each animation will play. `range` sets the values of both `hideRange` and `showRange`
  * `idleFrames`: Plays by default and after `showFrames` (Loops)
  * `hideFrames`: Plays when the player comes closer than `hideRange`
  * `hiddenFrames`: Plays after `hideFrames` (Loops)
  * `showFrames`: Plays when the player moves farther than `showRange`
  *  `Frames` attributes use the same formatting as the animations in the Sprites.xml (`0,1,2-5,6*3`)
* `<light>`: Attributes: `offsetX(float)`, `offsetY(float)`, `color(string)`, `alpha(float)`, `startFade(int)`, `endFade(int)` - Adds a VertexLight object to the decal at an offset, this appropriately adds a light to the decal, basically.
  * `color`: Sets the color to the hex string placed in this. Leave blank for White light.
  * `alpha`: Sets the opacity of the light, default value is full opacity (1.0)
  * `startFade` and `endFade`: The alpha of the light stays at (alpha) from radius 0 to startFade and then fades from (alpha) to 0 from radius startFade to endFade. 
* `<lightOcclude>`: Attributes: `x(int)`, `y(int)`, `width(int)`, `height(int)`, `alpha(float)` - Adds a light-blocking component to the decal in the shape of the rectangle described by the attributes
  * `alpha`: Sets the opacity of the light occluder, default value is full opacity (1.0) which will block all light.
  * Requires Everest version 3396 or higher (beta/dev)
* `<overlay>`: No Attributes - Overrides a tile entity's texture with the decal's texture (including transparency) where they overlap. Equivalent to object tiles. Allows you to e.g. add a "crack" decal to the edge of a dash block to indicate a secret.
  * Supports any tile entity with a Tile Interceptor component. Supported vanilla entities are: Coverup Wall, Crumble Wall On Rumble, Dash Block, Exit Block, Fake Wall, Falling Block, Badeline Boss Moving Block, and Intro Crusher.
  * Ignores all other properties.
  * Requires Everest version 3399 or higher (dev)
* `<scale>`: Attributes: `scaleX(float)`, `scaleY(float)` - multiples the scale of the decal by the values provided. This scaling applies after any manual scaling set in Ahorn or Loenn.
  * Requires Everest version 3442 or higher (dev)
* `<randomizeFrame>`: No Attributes - Chooses a random starting frame for animated decals.
  * Requires Everest version 3442 or higher (dev)

### Applying properties to multiple decals at once
If you need have multiple decals in your mod that need the same properties, you can apply properties to all of them, without having to duplicate the same `<decal>` element. There are two ways to do so:

* Using `/` at the end of the `path` attribute will select every decal that is located in the specified directory. Example:
  ```xml
  <decal path="catapillie/clouds/">
  ```
  This will affect: `catapillie/clouds/big`, `catapillie/clouds/small`, etc... But will not affect: `catapillie/clouds/blue/big`, etc...

* Using `*` at the end of the `path` attribute will select every decal whose path starts with the specified one, only if they are located in the same directory. Example:
  ```xml
  <decal path="catapillie/cloud*">
  ```
  This will affect: `catapillie/cloud_a`, `catapillie/cloudB`, etc... But will not affect: `catapillie/cloud`, `catapillie/clouds/custom`, etc...

Note that `<decal>` elements **are sorted before being applied depending on their type of selection**, and not in order inside the file. The order is:
- Folders (`/`)
- Matching paths (`*`)
- Regular single decal

For instance:
```xml
<decals>
	<decal path="catapillie/plant*">
		<!--properties-->
	</decal>
	<decal path="catapillie/gem">
		<!--properties-->
	</decal>
	<decal path="catapillie/clouds/">
		<!--properties-->
	</decal>
	<decal path="catapillie/plant_b*">
		<!--properties-->
	</decal>
</decals>
```
will, before being applied, be sorted to:
- `catapillie/clouds/`
- `catapillie/plant*`
- `catapillie/plant_b*`
- `catapillie/gem`

Note also that if two (or more) paths ending with `*` match the same decal, the most precise ones will always be applied last (see above).
If any issue is encountered, or if you have feedback about this, feel free to mention @catapillie on the [Celeste Discord](https://discord.com/invite/6qjaePQ).

### Adding Custom Properties
If you want to create a custom property, you need to create a [**Code Mod**](Code-Mod-Setup) and call the `AddPropertyHandler` method of the Decal Registry in your module's `Load` method. This will allow anyone to use the property as long as they have your mod installed. Note that property IDs need to be unique across all mods to avoid conflicts — it is recommended that you prepend your mod name to the property, e.g. `YourMod_propertyname`.

Here is an example using the `depth` attribute implemented by Everest:
```cs
DecalRegistry.AddPropertyHandler("depth", delegate(Decal decal, XmlAttributeCollection attrs) 
{
    if (attrs["value"] != null)
        decal.Depth = int.Parse(attrs["value"].Value);
});
```