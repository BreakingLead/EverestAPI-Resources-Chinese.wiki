# ⚠️ Using any Ahorn scripts might break your map if you're not careful! Remember to take a backup of your map before running anything.

# Table of Contents

* [Enabling the Debug Console](#enabling-the-debug-console)
* [Directories and Assets](#directories-and-assets)
  * [Change Map Package Name](#change-map-package-name)
  * [Change the Directory of all FG Decals](#change-the-directory-of-all-fg-decals)
  * [Change the Directory of all BG Decals](#change-the-directory-of-all-bg-decals)
  * [Copy Stylegrounds](#copy-stylegrounds)
* [Spinners](#spinners)
  * [Change Settings of all Frost Helper Spinners](#change-settings-of-all-frost-helper-spinners)
  * [Convert all Vanilla Spinners to Frost Helper Spinners](#convert-all-vanilla-spinners-to-frost-helper-spinners)
  * [Change Frost Helper Spinners to Vanilla Spinners](#change-frost-helper-spinners-to-vanilla-spinners)
* [Rooms](#rooms)
  * [Copy a Room from Another Map](#copy-a-room-from-another-map)
  * [Copy Room Within the Current Map](#copy-room-within-the-current-map)
  * [Remove all Vanilla Filler Rooms](#remove-all-vanilla-filler-rooms)
  * [Change Rooms Coordinates](#change-rooms-coordinates)
  * [Change Rooms Color](#change-rooms-color)
  * [Print Rooms List](#print-rooms-list)
* [Using the Julia Terminal](#_-the-julia-terminal)

## Enabling the Debug console
By default you will not be able to open the debug console. To enable it open ahorn and go to `Edit -> Settings -> Debug`, and check `Debug menu dropdown`. A debug dropdown will become available, with opening the console being one of its options.

## Directories and Assets

### Change Map Package Name

```julia
loadedState.map.package = "abc"
```

### Change the Directory of all BG Decals

```julia
for room in loadedState.side.map.rooms
    for bgdecal in room.bgDecals
        bgdecal.texture = replace(bgdecal.texture, "OldFolderName" => "NewFolderName")
    end
end
```

### Change the Directory of all FG Decals

```julia
for room in loadedState.side.map.rooms
    for bgdecal in room.bgDecals
        bgdecal.texture = replace(bgdecal.texture, "OldFolderName" => "NewFolderName")
    end
end
```

### Copy Stylegrounds

```julia
m = loadMap("AbsolutePathToYour.bin")
fg = deepcopy(m.style.foregrounds)
bg = deepcopy(m.style.backgrounds)
append!(loadedState.map.style.foregrounds, fg)
append!(loadedState.map.style.backgrounds, bg)
return true
```

## Spinners

### Change Settings of all Frost Helper Spinners

```julia
for room in loadedState.side.map.rooms
	for entity in room.entities
		if entity.name == "FrostHelper/IceSpinner"
			entity.data["directory"] = "danger/FrostHelper/icecrystal", # change to what you want
                        entity.data["spritePathSuffix"] = "", # change to what you want
                        entity.data["destroyColor"] = "b0eaff", # change to what you want
                        entity.data["tint"] = "ffffff", # change to what you want
                        entity.data["bloomAlpha"] = 0.0, # change to what you want
                        entity.data["bloomRadius"] = 0.0, # change to what you want
                        entity.data["moveWithWind"] = false, # change to what you want
                        entity.data["dashThrough"] = false, # change to what you want
                        entity.data["rainbow"] = false, # change to what you want
			entity.data["collidable"] = true # change to what you want
		end
	end
end
```

### Convert all Vanilla Spinners to Frost Helper Spinners

```julia
for room in loadedState.side.map.rooms
	for entity in room.entities
		if entity.name == "spinner"
			# create new spinner copying the old one
			newSpinner = Entity("FrostHelper/IceSpinner", Dict{String,Any}(
				"x" => entity.data["x"],
				"y" => entity.data["y"],
				"attachToSolid" => entity.data["attachToSolid"],
				"destroyColor" => "b0eaff", # change to what you want
				"directory" => "danger/FrostHelper/icecrystal", # change to what you want
                                "spritePathSuffix" => "", # change to what you want
				"tint" => "ffffff", # change to what you want
				"moveWithWind" => false, # change to what you want
				"dashThrough" => false, # change to what you want
				"bloomAlpha" => 0.0, # change to what you want
				"bloomRadius" => 0.0, # change to what you want
                                "rainbow" => false, # change to what you want
				"collidable" => true, # change to what you want
			), entity.id)
			push!(room.entities, newSpinner)
		end
	end
	
	# remove all vanilla spinners
	filter!(entity -> entity.name != "spinner", room.entities)
end
```

### Change Frost Helper Spinners to Vanilla Spinners

```julia
for room in loadedState.side.map.rooms
	for entity in room.entities
		if entity.name == "FrostHelper/IceSpinner"
			# create new spinner copying the old one
			newSpinner = Entity("spinner", Dict{String,Any}(
				"x" => entity.data["x"],
				"y" => entity.data["y"],
                                "attachToSolid" => entity.data["attachToSolid"],
				"color" => "Blue", # change to what you want - can be Blue,Red,Purple,Rainbow
				"dust" => false, # change to what you want
			), entity.id)
			push!(room.entities, newSpinner)
		end
	end
	
	# remove all Custom Spinners
	filter!(entity -> entity.name != "FrostHelper/IceSpinner", room.entities)
end
```

## Rooms

### Copy a Room from Another Map

```julia
m = loadMap("AbsolutePathToYour.bin")
roomName = "lvl_a-00"
room = getRoomByName(m, roomName)
push!(loadedState.map.rooms, room)
updateTreeView!(roomList, getTreeData(loadedState.map))
return true
```

### Copy Room Within the Current Map

```julia
roomName = "1"
room = getRoomByName(loadedState.map, roomName)
roomcopy = deepcopy(room)
roomcopy.name = "1-copy"
roomcopy.position = roomcopy.position .+ (200,200)
push!(loadedState.map.rooms, roomcopy)
updateTreeView!(roomList, getTreeData(loadedState.map))
return true
```

### Remove all Vanilla Filler Rooms

```julia
empty!(loadedState.map.fillers)
```

### Change Rooms Coordinates

```julia
for room in Ahorn.loadedState.map.rooms
    room.position = room.position .+ (0, 500)
end

updateTreeView!(roomList, getTreeData(loadedState.map))
```

### Change Rooms Color

```julia
for room in Ahorn.loadedState.map.rooms
    room.color = 0
end

updateTreeView!(roomList, getTreeData(loadedState.map))
```

### Print Rooms List

```julia
println.(getfield.(Ahorn.loadedState.map.rooms, :name))
```

Credit to orbittwz, JaThePlayer, and coloursofnoise for the wonderful scripts.

---

# >_ The Julia Terminal
The following scripts are designed to be run directly in the Julia terminal, *not* the Ahorn debug console.  
Most of these are not complete scripts, but snippets designed to pasted into the terminal in the desired sequence. A baseline knowledge of programming is highly recommended.

To write your own scripts, reference the [Maple Source](https://github.com/CelestialCartographers/Maple).

## Setup
In order to use Maple from any Julia terminal, it needs to be added to the global package scope:
```julia
julia> using Pkg
julia> Pkg.add(PackageSpec(url="https://github.com/CelestialCartographers/Maple.git"))
```
From then on, enter `using Maple` in every new terminal session to import and use the Maple package.

## General Snippets
### Change current working folder
```julia
cd("pathToNewFolder")
pwd() # Pring Working Directory
```

### Load and Save a Map
```julia
side = loadSide("filePath")
map = side.map
encodeSide(side, "filePath")
```

### Iterate through all map files in the current folder
```julia
for file in filter(f -> endswith(f, ".bin"), readdir("."))
	# do stuff
end
```

## Map Analysis
### Get all unique decals
```julia
set = Set(Base.map(d -> d.texture, Iterators.flatten([[room.bgDecals;room.fgDecals] for room in map.rooms])))
# sort and output to a file
write("decals.txt", join(sort(collect(set)), "\n"))
```

## Manipulations
### Remove all decals matching a string
```julia
for room in map.rooms
	filter!(d -> !startswith(d.texture, "starting text", room.fgDecals)
	filter!(d -> !startswith(d.texture, "starting text", room.bgDecals)
end
```
`startswith` can be replaced with `endswith` or `contains` as appropriate.  
Supports [Regular Expressions](https://docs.julialang.org/en/v1/manual/strings/#Regular-Expressions) such as "any letter" (`r"[a-zA-Z]"`).
