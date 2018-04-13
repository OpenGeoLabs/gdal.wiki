# Install notes

1. Launch OSGeo4W installation
2. Go to Advanced install
3. Install "Commandline_Utilities -> gdal-dev" + "Libs -> zstd"
4. Launch OSGeo4W Shell
5. Dev GDAL version (2.3.0) installed in C:\OSGeo4W64/apps/gdal-dev

```
$ C:\OSGeo4W64/apps/gdal-dev/bin/ogrinfo --version --config GDAL_DRIVER_PATH C:\OSGeo4W64\apps\gdal-dev\plugins
```
# Suppress geometry

```
C:\OSGeo4W64/apps/gdal-dev/bin/ogrinfo Export_vse.vfk -oo SUPPRESS_GEOMETRY=YES --config OGR_VFK_DB_OVERWRITE YES --config GDAL_DRIVER_PATH C:\OSGeo4W64\apps\gdal-dev\plugins
1: PAR (None)
2: BUD (None)
...
```

vs.

```
C:\OSGeo4W64/apps/gdal-dev/bin/ogrinfo Export_vse.vfk --config OGR_VFK_DB_OVERWRITE YES --config GDAL_DRIVER_PATH C:\OSGeo4W64\apps\gdal-dev\plugins
1: PAR (Polygon)
2: BUD (Polygon)
```