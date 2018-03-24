## Rendering a formspec

The main function to convert formspeclib formspecs to Minetest formspecs is `formspeclib.render()`.

Syntax: `formspeclib.render(formspec, safe_mode)`
- `formspec`: The formspeclib object to render.
- `safe_mode`: Optional. If it is enabled, the renderer does safety checks so the server (and client) does not crash. This, however, may reduce functionality, especially with the `inventory` object.