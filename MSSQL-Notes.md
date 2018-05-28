# Install notes

1. Launch OSGeo4W installation
2. Go to Advanced install
3. Install "Commandline_Utilities" -> "gdal-dev"
4. Install "Libs" -> "zstd" + "gdal-dev-mss" 
5. Launch OSGeo4W Shell

Note: Dev GDAL version (2.4.0) installed in C:\OSGeo4W64\apps\gdal-dev

```
C:\OSGeo4W64\apps\gdal-dev\bin\ogrinfo --version --config GDAL_DRIVER_PATH C:\OSGeo4W64\apps\gdal-dev\bin\gdalplugins
```
# Suppress geometry

```
-oo SUPRESS_GEOMETRY=YES/NO
```

Example:

```
C:\OSGeo4W64\apps\gdal-dev\bin\ogrinfo Export_vse.vfk -oo SUPPRESS_GEOMETRY=YES --config OGR_VFK_DB_OVERWRITE YES --config GDAL_DRIVER_PATH C:\OSGeo4W64\apps\gdal-dev\bin\gdalplugins
1: PAR (None)
2: BUD (None)
...
```

vs.

```
C:\OSGeo4W64\apps\gdal-dev\bin\ogrinfo Export_vse.vfk --config OGR_VFK_DB_OVERWRITE YES --config GDAL_DRIVER_PATH C:\OSGeo4W64\apps\gdal-dev\bin\gdalplugins
1: PAR (Polygon)
2: BUD (Polygon)
```

# File field

```
-oo FILE_FIELD=YES/NO
```

Example:

```
C:\OSGeo4W64\apps\gdal-dev\bin\ogrinfo Export_vse.vfk -oo FILE_FIELD=YES --config OGR_VFK_DB_OVERWRITE YES --config GDAL_DRIVER_PATH C:\OSGeo4W64\apps\gdal-dev\bin\gdalplugins SOBR -fid 1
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
    C:\OSGeo4W64\apps\gdal-dev\bin\ogr2ogr -f MSSQLSpatial !flag! -oo FILE_FIELD=YES -oo SUPPRESS_GEOMETRY=YES --config GDAL_DRIVER_PATH C:\OSGeo4W64\apps\gdal-dev\bin\gdalplugins --config OGR_VFK_DB_OVERWRITE YES --config MSSQLSPATIAL_LIST_ALL_TABLES YES --config MSSQLSPATIAL_USE_GEOMETRY_COLUMNS NO %connstr% %%f

    echo !time!
    
    set /A counter=!counter!+1
)
```

# Unittest

Requirement: Install "Libs" -> "gdal-dev-python"

Python script (test_import.py):

```
#!/usr/bin/env python

import os
import sys
import argparse

from osgeo import ogr

def scan_vfk_file(filename, data):
    read = False
    with open(filename) as fd:
        for line in fd:
            if line.startswith('&B'):
                read = True
            if not read:
                continue
            if line.startswith('&B'):
                name = line.split(';', 1)[0][2:].lower()
                if name not in data:
                    data[name] = 0
            if line.startswith('&D'):
                data[name] += 1
            
def scan_vfk_files(directory):
    data = {}
    for f in os.listdir(directory):
        if os.path.splitext(f)[1].lower() != '.vfk':
            continue
        scan_vfk_file(f, data)
    
    return data

def scan_db(connstr, data):
    dsn = ogr.Open(connstr)
    if not dsn:
        sys.exit("Unable to connect DB: {}".format(connstr))
    for idx in range(dsn.GetLayerCount()):
        layer = dsn.GetLayer(idx)
        name = layer.GetName().lower().split('.', 1)[1]
        if name not in data:
            print("{} not found in VFK files".format(name))
            continue
        if data[name] != layer.GetFeatureCount():
            print("{}: number differs ({}x{})".format(
                name, data[name], layer.GetFeatureCount()
            ))
        data.pop(name, None)

    if data:
        for key in data.keys():
            print("{} not found in DB".format(key))
    
def main(vfk_dir, connstr):
    data = scan_vfk_files(vfk_dir)
    scan_db(connstr, data)
    
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description='Test VFK-MSSQL import')
    parser.add_argument('--vfk',
                        metavar='DIR',
                        type=str,
                        required=True,
                        help='input VFK data directory')
    parser.add_argument('--db',
                        type=str,
                        required=True,
                        help='DB connection string')

    args = parser.parse_args()

    sys.exit(main(
        args.vfk,
        args.db
    ))
```

Batch launcher (test_import.bat):

```
@echo off

setlocal enabledelayedexpansion

set connstr="MSSQL:database=kn;trusted_connection=yes;server=geo103\kartografiesql"
set inputdir=.

set PYTHONPATH=C:\OSGeo4W64\apps\gdal-dev\pymod\Lib\site-packages
set PATH=C:\OSGeo4W64\apps\gdal-dev\bin;%PATH%
set GDAL_DRIVER_PATH=C:\OSGeo4W64\apps\gdal-dev\bin\gdalplugins
set MSSQLSPATIAL_LIST_ALL_TABLES="YES"

echo !time!
C:\OSGeo4W64\bin\python.exe ./test_import.py --vfk %inputdir% --db %connstr%
echo !time!
```
