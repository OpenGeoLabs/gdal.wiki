# Install notes

1. Launch OSGeo4W installation
2. Go to Advanced install
3. Install "Commandline_Utilities -> gdal-dev"
4. Install "Libs -> zstd" + "gdal-dev-mss"
5. Launch OSGeo4W Shell

Note: Dev GDAL version (2.4.0) installed in C:\OSGeo4W64/apps/gdal-dev

```
$ C:\OSGeo4W64/apps/gdal-dev\bin\ogrinfo --version --config GDAL_DRIVER_PATH C:\OSGeo4W64\apps\gdal-dev\bin\gdalplugins
```
# Suppress geometry

```
C:\OSGeo4W64/apps/gdal-dev\bin\ogrinfo Export_vse.vfk -oo SUPPRESS_GEOMETRY=YES --config OGR_VFK_DB_OVERWRITE YES --config GDAL_DRIVER_PATH C:\OSGeo4W64\apps\gdal-dev\bin\gdalplugins
1: PAR (None)
2: BUD (None)
...
```

vs.

```
C:\OSGeo4W64/apps/gdal-dev\bin\ogrinfo Export_vse.vfk --config OGR_VFK_DB_OVERWRITE YES --config GDAL_DRIVER_PATH C:\OSGeo4W64\apps\gdal-dev\bin\gdalplugins
1: PAR (Polygon)
2: BUD (Polygon)
```