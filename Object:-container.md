# The `container` object

This object allows you to create containers inside your formspec that offset all child objects.

## Parameters:

- `x`: The `x` (from the left) position of the container.
- `y`: The `y` (from the top) position of the container.
- **Other**: Any unnamed parameter in the list must be an object and will be rendered inside the container.

## Example

~~~lua
{
    type = "container",
    x = 1,
    y = 1,
    
    {
        type = "text",
        x = 0,
        y = 1,
        text = "Hello, world! I should be at x = 1 and y = 2!",
    },
},
~~~