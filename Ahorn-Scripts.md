# ⚠️ Using any Ahorn scripts might break your map if you're not careful! Remember to take a backup of your map before running anything.

# Table of Contents

* [Directories and Assets](#directories-and-assets)
  * [Locate Dependency for all Decals](#locate-dependency-for-all-decals)
  * [Change Map Package Name](#change-map-package-name)
  * [Change the Directory of all Decals](#change-the-directory-of-all-decals)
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

# Maple Setup Instructions

In order to be able to use some commands here (marked with a ⚠️ symbol) you will need to download and install maple. To do this, open the julia console and paste in the following:

```julia
julia> using Pkg
julia> Pkg.add(PackageSpec(url="https://github.com/CelestialCartographers/Maple.git"))
```

Then, enter `using Maple` to start using Maple - this should allow you to paste in and run commands for your map(s).

## Directories and Assets

### Locate Dependency for all Decals
⚠️ This command depends on Maple

```julia
map = loadMap("path")

Set(Base.map(d -> d.texture, Iterators.flatten([room.bgDecals for room in map.rooms])))

for room in map.rooms
	filter!(d -> !startswith(d.texture, r"[a-zA-Z]"), room.bgDecals)
end

encodeMap(map, "path")

set = Set()
for file in filter(f -> endswith(f, ".bin"), readdir("."))
	map = loadMap(file)
	union!(set, Base.map(d -> d.texture, Iterators.flatten([room.bgDecals for room in map.rooms])))
end

sorted = sort(collect(set))
open("decals.txt", "w") do f
	for decal in sorted
		write(f, decal);write(f, "\n")
	end
end

function removeDecals(path)
	map = loadMap(path)

	for room in map.rooms
		filter!(d -> !startswith(d.texture, r"[a-zA-Z]"), room.bgDecals)
	end

	encodeMap(map, path)
end

for file in filter(f -> endswith(f, ".bin"), readdir("."))
	removeDecals(file)
end
```

### Change Map Package Name

```julia
loadedState.map.package = "abc"
```

### Change the Directory of all Decals

```julia
for room in loadedState.side.map.rooms
    for bgdecal in room.bgDecals
        bgdecal.texture = replace(bgdecal.texture, "BeefyUncleTorre" => "Glyph")
    end
end
```

### Copy Stylegrounds

```julia
celesteDir = get(Ahorn.config, "celeste_dir", "")
m = loadMap(joinpath(celesteDir, "Content", "Maps", "2-OldSite.bin"))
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
			entity.data["collidable"] = true, # change to what you want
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
celesteDir = get(Ahorn.config, "celeste_dir", "")
m = loadMap(joinpath(celesteDir, "Content", "Maps", "4-GoldenRidge.bin"))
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