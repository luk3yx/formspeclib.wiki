# The `textbox` object

This object allows you to create text boxes that users can edit inside your formspec.

## Parameters:

- `x`: The `x` (from the left) position of the item.
- `y`: The `y` (from the top) position of the item.
- `width`: The width of the text box.
- `height` *(optional)*: The height of the text box. If this is not specified, you will not get a multi-line text box.
- `name`: The internal name of the text box, used in callbacks.
- `label` *(optional)*: The label to put on top of the text box. If this is not specified, the label will not be displayed.
- `default` *(optional)*: The default value of the text box.
- `password` *(optional)*: If this is set, the text box will become a password entry. This is incompatible with `height` and `default`.

## Example

~~~lua
{
    type = "textbox",
    x = 1,
    y = 1,
    width = 4,
    height = 3,
    name = "comment",
    label = "Enter your comment here.",
    default = "It was good.",
    password = false,
},
~~~