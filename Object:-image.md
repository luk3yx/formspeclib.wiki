# The `image` object

This object allows you to create images inside your formspec.

## Parameters:

- `x`: The `x` (from the left) position of the item.
- `y`: The `y` (from the top) position of the item.
- `width` *(optional)*: The width of the image. Will fall back to `height` or `1`.
- `height` *(optional)*: The height of the image. Will fall back to `width` or `1`.
- `image`: The image to display.

## Example

~~~lua
{
    type = "image",
    x = 1,
    y = 1,
    width = 1,
    height = 1,
    image = "default_gold_ingot.png",
},
~~~