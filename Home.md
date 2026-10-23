Welcome to the SnapticBase wiki!

>[!NOTE]
> This is meant for developers.
> If you are just a mod user, [install it like any regular mod](https://github.com/xNasuni/SnapticBase/releases/latest)

see how to use the snapticbase block in `mod.toml`:
```toml
id = "example"

[meta]
name = "Example"
version = "0.1.0"
authors = ["you!"]
...

[snapticbase]
# optional, hard dependencies list
# format is "modid@target", or "modid". if there is no target version, the check is just if a mod by the id "modid" is loaded
# otherwise, the target version is computed based on the currently loaded version. all mods must use semver

# your mod entrypoint will still load, this just gives the user a more clearer error message if it is related to dependencies
dependencies = [
    "snapticbase@>=0.2.0",
    "harddependency@0.5.3",
    "othermod@0.1.x",
    "somemod"
]
# optional, entry enum name must be unique
custom_levels = [
    ["ENUM_NAME", "res://path/to/map.tscn"],
    ["ENUM2_NAME", "res://path/to/map2.tscn"],
    ["ENUM3_NAME", "res://path/to/map3.tscn"]
]
```