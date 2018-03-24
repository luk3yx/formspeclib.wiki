# The pre-baked `formspeclib:node_inventory`

This pre-baked inventory allows you to easily put the current node's inventory inside your formspec.

## Parameters:

- `x`: The `x` (from the left) position of the inventory.
- `y`: The `y` (from the top) position of the inventory.
- `width` *(optional)*: The width of the inventory. Default: `8`.
- `height` *(optional)*: The height of the inventory. Default: `4`.

## Example

~~~lua
{
    type = "formspeclib:node_inventory",
    x = 1,
    y = 1,
    width = 10,
    height = 5,
},
~~~