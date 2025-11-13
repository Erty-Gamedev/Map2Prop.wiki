There's two ways to use Map2Prop: With out without *mapcompile*.

With either method, the objects will be converted and exported as SMD files and a QC file will be generated as well. If the path to a *Sven Co-op studiomdl executable* has been set up, it will call it with the QC to compile the MDL model for you.

## Without (drag-&-drop)

This is the simplest and most basic way to use the application.

Simply drag-&-drop a map file onto the executable (or call it on the commandline with the map file as the argument). The entire map will be merged into one model, with the exception of any *func_map2prop* entities with the *own_model* key set to `1` which will become their own models.

## With *mapcompile*

This method allows seamless integration of Map2Prop into the compilation process.

By using the `--mapcompile` argument on the executable it will export a MAP file where all *func_map2prop* entities have been replaced by a specified model entity (env_sprite/cycler/item_generic/env_model etc). This way you may continue mapping without having to replace any converted geometry by yourself, and it makes it easier to iterate on these objects.

To use this method, create a new compilation step *before* the CSG tool. An example setup is show below:

<img width="625" height="394" alt="image" src="https://github.com/user-attachments/assets/b01a3434-f6cc-4e54-b2a5-1e458fbbc5d5" />

You may specify an extension such as `.jmf` or `.rmf` as well for the file argument (both of these will provide greater precision and therefore have better mesh fidelity than MAP format).

If you're working with a MAP format, such as when using Trenchbroom, you may wish to copy the MAP file first, then process it with Map2Prop, then copy this version to where CSG and the rest of the compile tools will be called on it.