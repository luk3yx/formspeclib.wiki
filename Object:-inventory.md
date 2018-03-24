# The `inventory` object

This object allows you to add an inventory to your formspec.

## Parameters:

- `x`: The `x` (from the left) position of the item.
- `y`: The `y` (from the top) position of the item.
- `width`: The width of the inventory. If this is 3, three inventory rows will be displayed.
- `height`: The height of the inventory.
- `location` *(optional)*: The location of the inventory. Default: `current_player`. It is normally one of the following<sup>[[Source]](http://dev.minetest.net/Lua_Table_Formspec)</sup>:
  - `current_player`: The current player's inventory. Allowed in safe mode.
  - `context`: The selected node. Allowed in safe mode.
  - `player:<player>`: `<player>`'s inventory. Not allowed in safe mode.
  - `nodemeta:<X>,<Y>,<Z>`: The inventory of the node at `<X>,<Y>,<Z>`. Not allowed in safe mode.
  - `detached:<name>`: The detached inventory `<name>`. Not allowed in safe mode.
- `name` *(optional)*: The name of the inventory. Default: `main`.
- `start_at` *(optional)*: The position to start at. If this is 3, the first three inventory items will be hidden.
- `shift_click` *(optional)*: If set, you can Shift+Click items in this inventory to move them to other shift_click inventories.

## Example

~~~lua
{
    type = "inventory",
    x = 1,
    y = 1,
    width = 8,
    height = 4,
    location = "current_player",
    name = "main",
    start_at = 0,
    shift_click = true,
},
~~~