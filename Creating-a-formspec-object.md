## Creating a formspec object

You may create a custom formspec object (to be used inside other formspecs) with the function
`formspeclib.register_object()`.

Syntax: `formspeclib.register_object(name, safe_mode)`
- `name`: The name of the object. This should be prefixed with your mod name.
- `safe_mode`: If the renderer is in "safe mode", when neither the server or client can crash. You should refrain from creating formspecs that may cause a crash while using this command.

The function should return `false`, to identify an error, a string to be
directly added to the formspec, or a formspeclib formspec to be processed again.