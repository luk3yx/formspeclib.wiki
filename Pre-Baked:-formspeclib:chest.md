# The pre-baked `formspeclib:chest`

This pre-baked inventory allows you to easily create chests. If `x` and `y` are not set, the formspec will set a `width` and `height` for you.

## Parameters:

- `x` *(optional)*: The `x` (from the left) position of the inventory.
- `y` *(optional)*: The `y` (from the top) position of the inventory.
- `width` *(optional)*: The width of the node's inventory. Default: `8`.
- `height` *(optional)*: The height of the node's inventory. Default: `4`.

## Example

~~~lua
{
    type = "formspeclib:chest",
    x = 0,
    y = 0,
    width = 8,
    height = 4,
},
~~~