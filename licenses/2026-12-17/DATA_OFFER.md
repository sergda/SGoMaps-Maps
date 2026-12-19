# Исходные данные выпуска карт

Данные © OpenStreetMap contributors по ODbL 1.0. Для получателей растровых карт бесплатно доступен точный публичный источник, а также способ воспроизвести использованную машиночитаемую производную базу. [Авторство OpenStreetMap](https://www.openstreetmap.org/copyright) · [ODbL 1.0](ODbL-1.0.txt)

Снимок `central-fed-district-261217.osm.pbf` содержит данные на **2026-12-17T21:20:51Z**. Размер **892 909 133 байта**, SHA-256 `776d04f0e207ca6b34a37811508ce0469c5bbb62af67310d4c00619dc22bab79`. [PBF в выпуске карт](https://github.com/sergda/SGoMaps-Maps/releases/download/maps-ru-2026-12-17-r1/central-fed-district-261217.osm.pbf) · [Датированный источник Geofabrik](https://download.geofabrik.de/russia/central-fed-district/central-fed-district-261217.osm.pbf)

## Восстановление использованной базы

Сверьте размер и SHA-256 снимка. Используйте GDAL 3.13.3 со штатным драйвером OSM в пустом рабочем каталоге. Сначала восстановите геометрии из всего PBF. Пространственный фильтр на втором шаге выбирает пересекающие прямоугольник объекты с их целыми геометриями. Выходной формат GeoPackage, система координат EPSG:3857.

```python
from osgeo import gdal

gdal.UseExceptions()
gdal.SetConfigOption("OGR_SQLITE_JOURNAL", "DELETE")
layers = ["points", "lines", "multipolygons"]

with gdal.OpenEx(
    "central-fed-district-261217.osm.pbf",
    gdal.OF_VECTOR,
    allowed_drivers=["OSM"],
    open_options=["MAX_TMPFILE_SIZE=64", "TAGS_FORMAT=JSON", "COMPRESS_NODES=YES"],
) as source:
    with gdal.VectorTranslate(
        "district.gpkg", source, format="GPKG", layers=layers,
        options=["-gt", "65536"],
    ) as database:
        database.FlushCache()

with gdal.VectorTranslate(
    "regional.gpkg", "district.gpkg", format="GPKG", layers=layers,
    spatFilter=[34.598495500000006, 53.9556959, 40.7547168, 57.258511799999994],
    spatSRS="EPSG:4326", dstSRS="EPSG:3857", makeValid=True,
    geometryType="PROMOTE_TO_MULTI", options=["-gt", "65536"],
) as database:
    database.FlushCache()
```

Прямоугольник рассчитан по административным отношениям RU-MOW (102269) и RU-MOS (51490) с `boundary=administrative` и `admin_level=4`. После проверки геометрии границы расширены на 0,55° по долготе и 0,30° по широте. В `regional.gpkg` было 1 348 264 точки, 2 420 338 линий и 3 844 616 мультиполигонов. Геоданные сторонних поставщиков не добавлялись.

Оформление применялось в QGIS 3.44.16-Solothurn. Для отрисовки АЗС использованы точки с `amenity=fuel` и внутренние репрезентативные точки полигонов с тем же тегом, если внутри полигона нет соответствующей точки. Пустые геометрии исключены, составные точки разбиты. Водоёмы учитывают `landuse=reservoir`. Для подписей использовано `name:ru` при наличии и `name` в остальных случаях. Растровый вывод не требуется для восстановления машиночитаемой базы.
