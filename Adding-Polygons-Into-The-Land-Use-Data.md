**Given:** A [smoothed](https://github.com/boku-ilen/landscapelab/wiki/Preprocessing-and-Smoothing-Land-Use) land-use image `land-use.tif`

1. Rasterize the polygons to a fixed value corresponding to the desired land-use ID (according to the [land-use ID table](https://github.com/boku-ilen/landscapelab/wiki/Land-Use-IDs))
2. Run `r.null` to encode nodata as '0' (empty pixels are ignored in the next step otherwise)
3. Combine the two raster images with the Raster Calculator: `("polygon-rasterized" != ENCODED_ID) * "land-use" + ("polygon-rasterized" = ENCODED_ID) * "polygon-rasterized"` (replace ENCODED_ID with the ID used in step 1!)

For me, the result was always a float32 image, but we need byte-encoded images (for gdal2tiles). If that is the case:

4. Run Translate on the raster image and change the type from float32 to byte