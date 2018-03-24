# The `button` object

This object allows you to create interactive buttons inside your formspec.

## Parameters:

- `x`: The `x` (from the left) position of the item.
- `y`: The `y` (from the top) position of the item.
- `width`: The width of the button.
- `height` *(optional)*: The height of the button. Defaults to `1`.
- `name`: The internal name for the button, used in your callback program.
- `text`: The text to display in the button.
- `quit` *(optional)*: This tells the client whether to close the formspec when the button is pressed.
- `image` *(optional)*: The background image to display in the button. This can be an item name (`default:dirt`) if `quit` is not set.

## Example

~~~lua
{
    type = "button",
    x = 1,
    y = 1,
    width = 8,
    height = 1,
    name = "quit",
    text = "Close dialog",
    quit = true,
    image = "default_lava.png",
},
~~~