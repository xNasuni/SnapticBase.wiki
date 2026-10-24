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

### settings
declare each setting once with a default. the default decides the type too
currently supported types: `bool`, `String`, `float`, `int`, or `Color` (rgb no alpha)
the values are saved for you as soon as they're modified at `user://snaptic/settings/<modid>.json

```gdscript
func _ready() -> void:
    ...SnapticBase.register...
    var store = SnapticBase.settings("testmod")
    store.define("enabled", true)
    store.define("player_color", Color(0.4, 0.8, 1.0))
    SnapticBase.add_settings_page(id, _build_settings)

func _build_settings(panel) -> void:
    var page = panel.add_tab("General")
    page.add_toggle("Enabled", "enabled")
    page.add_color("Player Color", "player_color")
```

modify or read them back whenever:

```gdscript
var store = SnapticBase.settings(get_meta("mod").id)
store.get_bool("enabled")
store.get_string("greeting")
store.get_number("volume")
store.get_color("player_color")
store.set_value("volume", 0.8)
store.reset("volume") # this sets it back to the default that was defined by you
store.changed.connect(func(key, value): print(key, " = ", value))
```

`add_settings_page` puts a Settings button for your mod in the mods menu and `_build_settings` is called the first time that it's opened
a panel can have several tabs and each tab is just a page of rows that go downward

| row | setting type | |
|---|---|---|
| `add_toggle(label, key)` | `bool` | a checkbox |
| `add_slider(label, key, min, max, step)` | `float` | a slider with its value next to it |
| `add_choice(label, key, ["a", "b"])` | `String` | a dropdown, the default mmust be one of the options |
| `add_text(label, key)` | `String` | a text field, saved on enter or when you like click away |
| `add_color(label, key)` | `Color` | a swatch, click it to pick a color |

every row has a reset button that shows up when the value isn't the default
anything else you `add_child` to a page goes below the previous row, and `page.set_preview(node)` puts a node on the right side of the tab incase you wanna make any custom like widgets

```gdscript
func _build_settings(panel) -> void:
    var page = panel.add_tab("Player")
    page.add_color("Player Color", "player_color")
    page.set_preview(my_preview_node)
```
