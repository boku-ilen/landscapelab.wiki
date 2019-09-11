1. Apply your landscapelab-server python environment to Blender's python. On Linux, we've done this by manually adapting the python path like in the commented out lines in `create_buildings.py`. On Windows, we've copied the python libraries over to Blender. (Both are hacky and ugly, but since Blender uses its own python environment, we can't do much else) 
2. In `create_buildings.py`, adapt the values in `db` to the database that should be used
3. Adapt `HEIGHT_FIELD_NAME` in the `import_building_footprints.py` command to the name of the shapefile field where the height is stored
4. Adapt `SERVER_WD` in `create_buildings.py` to the path to the working directory which should be used (it should contain the textures, and the building 3D models will be dropped here into an `out` folder)
5. Run the script: `python manage.py import_building_footprints --filename /path/to/buildings.shp --scenario_id 10`

TODO: Conversion to DSCN files