# The `combobox` object

This object allows you to create combo boxes inside your formspec.

## Parameters:

- `x`: The `x` (from the left) position of the item.
- `y`: The `y` (from the top) position of the item.
- `width`: The width of the combo box.
- `height`: *(optional)*: The height of the combo box. If this is set, instead of being a drop-down menu, the box will become a list.
- `name`: The internal name of the combo box. This is used in callbacks.
- `items`: A list of items to display in the combo box.
- `label`: *(optional)*: The label displayed above the combo box. If this is not specified, no label is displayed.
- `default`: *(optional)*: The default value for the combo box.

## Example

~~~lua
{
    type = "combobox",
    x = 1,
    y = 1,
    width = 3,
    name = "gift",
    items = {"Bread", "Cookie", "Corium"},
    label = "What gift do you want?",
    default = "Corium",
},
~~~