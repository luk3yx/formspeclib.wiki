# The `text` object

This object allows you to create read-only labels inside your formspec.

## Parameters:

- `x`: The `x` (from the left) position of the item.
- `y`: The `y` (from the top) position of the item.
- `align` *(optional)*: How to align the text. Possible values: `left`, `center`/`centre`, `vertical`.
- `width` *(optional)*: The width of the label, if `align` is set to `center`/`centre`.
- `height` *(optional)*: The height of the label, if `align` is set to `center`/`centre`.
- `text`: The text to display in the label.

## Example

~~~lua
{
    type = "text",
    x = 1,
    y = 1,
    align = "left",
    text = "Hello, world!",
},
~~~