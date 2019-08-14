**Given:** A heightmap image with float32 pixels `heightmap.tiff`

1. Encode the float32 pixels into RGB-channels: `python manage.py float32_to_rgb_heightmap --imagepath path/to/heightmap.tiff` &rarr; `converted.tif`
2. [Tile the resulting `converted.tif`](https://github.com/boku-ilen/landscapelab/wiki/Tiling-a-Raster-Image)