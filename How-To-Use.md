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

---

## Commandline arguments

```txt
Positional arguments:
  input                 .map/.rmf/.jmf/.obj/.ol file to convert
  -v | --version        print current version
  -h | --help           show this help message and exit

Options:
  -c | --mapcompile     modify .map input to replace func_map2prop with model entities after compile
  -a | --noautocompile  do not automatically compile the model after conversion
  -o | --output         specify an output directory
  -g | --gameconfig     game config to use from config.ini
  -m | --studiomdl      path to SC studiomdl.exe
  -w | --wadlist        path to text file listing .wad files
  -n | --wadcache       max number of .wad files to keep in memory
  -s | --smoothing      angle threshold for applying smoothing (use 0 to smooth all edges)
  -t | --time           timeout for running studiomdl.exe (default 60.0 seconds)
  --verbose             enable verbose logging
  --renamechrome        rename chrome textures (disables chrome)
  --eager               use eager triangulation algorithm (faster)

QC options:
  --outputname          filename for the finished model
  --scale               scale the model by this amount (default 1.0)
  --gamma               darken/brighten textures (default 1.8)
  --offset x y z        X Y Z offset to apply to the model (default 0 0 0)
  --rotate              rotate the model by this many degrees
```