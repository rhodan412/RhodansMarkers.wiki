# Settings and keybinds

Type `/rm` to open Rhodan's Markers settings. The panel is also available through the WoW AddOn settings interface.

| Setting | Effect |
| --- | --- |
| Enable target marking | Shows or hides the button when the dungeon and role conditions are met |
| Enable Tank marker | Allows tank targeting and marking |
| Enable Healer marker | Allows healer targeting and marking |
| Tank and Healer icon menus | Set the raid icon for each role; the two choices must differ |
| Marking keybind | Assigns a key combination to the button's left-click action |

The default icons are **Star** for tank and **Moon** for healer. Changes to these settings are stored in the account-wide `RhodansMarkersSettings` SavedVariables table.

## Set or clear a keybind

Left-click the **Marking keybind** picker, then press the key combination you want. Press **Escape** to cancel capture. Press **Backspace** or **Delete**, or right-click the picker, to clear the binding.

The key acts like a left-click on the button: it targets the tank when no eligible role is targeted, or applies the configured icon when an eligible tank or healer is targeted. The keybind is optional. The button itself can still be used with the mouse.

## Chat commands

| Command | Action |
| --- | --- |
| `/rm` | Open settings |
| `/rm on` | Enable the addon |
| `/rm off` | Disable the addon |

The addon does not allow changes to the protected button while you are in combat. Make setting and keybind changes outside combat.

[Button and markers](https://github.com/rhodan412/RhodansMarkers/wiki/Button-and-Markers) · [Home](https://github.com/rhodan412/RhodansMarkers/wiki)
