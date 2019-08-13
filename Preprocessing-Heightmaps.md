**Given:** A heightmap image with float32 pixels `heightmap.tiff`

1. Encode the float32 pixels into RGB-channels: `python manage.py float32_to_rgb_heightmap --imagepath path/to/heightmap.tiff` &rarr; `converted.tif`
2. Turn the result into tiles: `python gdal2tiles.py -r near -z '12-20' -s EPSG:3857 converted.tif` (creates LODs 12 to 20 with nearest neighbor scaling, since the RGB encoded values don't play nicely with interpolation)
3. Fix the naming of the tiles so they conform to our standard: `python manage.py tms_to_osm_tilenames --pyramidpath converted` (gdal2tiles names the y-coordinate by the TMS standard, while we use the OSM naming in our pyramids)