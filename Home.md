Welcome to the SnapticBase wiki!

>[!NOTE]
> This is meant for developers.
> If you are just a mod user, [install it like any regular mod](https://github.com/xNasuni/SnapticBase/releases/latest)

## the snapticbase block in `mod.toml`:
```toml
id = "example"

[meta]
name = "Example"
version = "0.1.0"
authors = ["you!"]
...

[snapticbase]
# format is "modid@target", or "modid". the base check is just if a mod by the id "modid" is loaded, the target is optional
# the target is evaluated against the mod's version string. it is flexible

# your mod entrypoint will still load even with dependency errors, this just gives the user a more clearer error message if it is related to dependencies
# some example usage is here to make it make more sense

# optional, hard dependencies list
dependencies = [
    "snapticbase@0.2.x", # if snapticbase's version is at least 0.2.x (recommended)
    "testmod@>=0.2.0", # if testmod's version is greater than or equal to 0.2.0 (0.2.0 will match, 0.2.1 will match, 0.3.0 will match)
    "harddependency@0.5.3", # if harddependency is any version except exactly 0.5.3 it will not match
    "othermod@0.1.x*", # if othermod's version is 0.1.2-beta or 0.1.3 or 0.1.3-beta it will match
    "somemod" # if somemod is loaded at all no matter what version it'll match
]
# optional, entry enum name must be unique
custom_levels = [
    ["ENUM_NAME", "res://path/to/map.tscn"],
    ["ENUM2_NAME", "res://path/to/map2.tscn"],
    ["ENUM3_NAME", "res://path/to/map3.tscn"]
]
```

## the snapticbase api
### registration
in order to have an entry in the mods menu, you must register your own mod like this
```gdscript
# mod.gd
const SnapticBase := preload("res://gdpatch/mods/snapticbase/mod.gd")

func _ready() -> void:
    var mod := SnapticBase.register("testmod", get_script().resource_path.get_base_dir())
```