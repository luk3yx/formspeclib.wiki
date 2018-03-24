## The formspec format

Instead of using a string, like traditional Minetest formspecs, formspeclib uses a lua table. This, in most cases, makes it easier to edit and create formspecs.

A hello world formspec is as follows:

~~~lua
{
    width = 5,
    height = 0.5,
    {
        type = "text",
        text = "Hello, world!",
        x = 0.25,
        y = 0.125,
        width = 4.5,
        align = "centre", -- This can be both US and UK spelling.
    },
}
~~~

The following formspec objects exist:

| formspeclib object | Minetest formspec type(s) |
| ------------------ | ------------------------- |
| text               | label, vertlabel          |
| image              | image                     |
| button             | button, image_button, button_exit, item_image_button, image_button_exit |
| textbox            | field, pwdfield, textarea |
| combobox           | textlist, dropdown        |
| inventory          | list                      |

When rendered, the best fitting formspec object is chosen and applied (for
example, if you create a `combobox`, specifying the height will create a
`textlist`, while omitting it creates a `dropdown`).