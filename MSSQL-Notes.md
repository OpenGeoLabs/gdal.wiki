# Install notes

1. Launch OSGeo4W installation
2. Go to Advanced install
3. Install "Commandline_Utilities -> gdal-dev"
4. Install "Libs -> zstd" + "gdal-dev-mss"
5. Launch OSGeo4W Shell

Note: Dev GDAL version (2.4.0) installed in C:\OSGeo4W64/apps/gdal-dev

```
C:\OSGeo4W64/apps/gdal-dev\bin\ogrinfo --version --config GDAL_DRIVER_PATH C:\OSGeo4W64\apps\gdal-dev\bin\gdalplugins
```
# Suppress geometry

```
-oo SUPRESS_GEOMETRY=YES/NO
```

Example:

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

# File field

```
-oo FILE_FIELD=YES/NO
```

Example:

```
C:\OSGeo4W64/apps/gdal-dev\bin\ogrinfo Export_vse.vfk -oo FILE_FIELD=YES --config OGR_VFK_DB_OVERWRITE YES --config GDAL_DRIVER_PATH C:\OSGeo4W64\apps\gdal-dev\bin\gdalplugins SOBR -fid 1
...
KODCHB_KOD: Integer (2.0)
VFK_FILENAME: String (255.0)
OGRFeature(SOBR):1
...
  KODCHB_KOD (Integer) = 4
  VFK_FILENAME (String) = Export_vse.vfk
  POINT (-780513.22 -1163996.28)
...
```

# VFK2MSSQL Batch File

```
@echo off

setlocal enabledelayedexpansion

set connstr="MSSQL:database=kn;trusted_connection=yes;server=..."

echo !time!

set counter=0
for %%f in (*.vfk) do (
    echo %%f
    if !counter! == 0 (
       set flag=-overwrite -lco PRECISION=NO
    ) else (
       set flag=-append
    )

    REM VFK->MSSQL
    C:\OSGeo4W64\apps\gdal-dev\bin\ogr2ogr -f MSSQLSpatial !flag! -oo FILE_FIELD=YES -oo SUPPRESS_GEOMETRY=YES --config GDAL_DRIVER_PATH C:\OSGeo4W64\apps\gdal-dev\bin\gdalplugins --config OGR_VFK_DB_OVERWRITE YES --config MSSQLSPATIAL_LIST_ALL_TABLES YES %connstr% %%f

    echo !time!
    
    set /A counter=!counter!+1
)
```

## Alternative approach

Indirect, but currently faster.

Replace

```
    REM VFK->MSSQL
    C:\OSGeo4W64\apps\gdal-dev\bin\ogr2ogr -f MSSQLSpatial !flag! -oo FILE_FIELD=YES -oo SUPPRESS_GEOMETRY=YES --config GDAL_DRIVER_PATH C:\OSGeo4W64\apps\gdal-dev\bin\gdalplugins --config OGR_VFK_DB_OVERWRITE YES --config MSSQLSPATIAL_LIST_ALL_TABLES YES %connstr% %%f
```

with

```
    REM VFK->DB->MSSQL
    C:\OSGeo4W64\apps\gdal-dev\bin\ogrinfo -oo FILE_FIELD=YES -oo SUPPRESS_GEOMETRY=YES --config GDAL_DRIVER_PATH C:\OSGeo4W64\apps\gdal-dev\bin\gdalplugins --config OGR_VFK_DB_OVERWRITE YES %%f 1>nul
    C:\OSGeo4W64\apps\gdal-dev\bin\ogr2ogr -f MSSQLSpatial !flag! --config GDAL_DRIVER_PATH C:\OSGeo4W64\apps\gdal-dev\bin\gdalplugins --config MSSQLSPATIAL_LIST_ALL_TABLES YES %connstr% %%~nf.db
```
