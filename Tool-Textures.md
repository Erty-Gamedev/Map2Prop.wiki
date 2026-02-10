Certain textures that can be found in either halflife.wad or zhlt.wad have special properties when used with Map2Prop. Any faces with these textures will be removed after processing.

## NULL

Just as with map compile tools, any faces with NULL texture will be stripped out of the mesh.

## BEVEL / CLIPBEVEL

All vertics within the volume of a brush covered in BEVEL texture will be smooth-shaded.

Meanwhile all vertices within the volume of a CLIPBEVEL brush will be flat-shaded.

## BOUNDINGBOX

Used to set the values for the `$bbox` QC command.

## CLIP

Similar to BOUNDINGBOX but for the `$cbox` QC command for manually setting the model’s clipping box, for example in case the model compiler gets it wrong and the model is culled from rendering when it shouldn’t be.

This useful for when using studiomdl provided by the current version of Sven Co-op SDK that has a bug where it occasionally miscalculates the clipping box.

## CONTENTWATER

Any brushes with at least one face textured with CONTENTWATER will have all its faces duplicated and flipped, essentially turning off backface culling. The faces with CONTENTWATER will be stripped out.

## ORIGIN

The center of a brush completely covered in this texture will be used as the model’s origin point.