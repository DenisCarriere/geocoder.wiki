[<< Back to Home](http://deniscarriere.github.io/geocoder/)

# OpenStreetMap

Nominatim (from the Latin, 'by name') is a tool to search OSM data by name 
and address and to generate synthetic addresses of OSM points (reverse geocoding).
Using Geocoder you can retrieve OSM's geocoded data from Nominatim.

## Python Example

```python
>>> import geocoder # pip install geocoder
>>> g = geocoder.osm('11 Wall Street, New York')
>>> g.json
...
```

## Using your own OSM Server

```python
>>> g = geocoder.osm('11 Wall Street, New York', 
                  url='http://nominatim.openstreetmap.org/search')
```

## Parameters

* `location`: Your search location you want geocoded.
* `url`: Custom OSM Server URL location

## References

* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [Nominatim](http://wiki.openstreetmap.org/wiki/Nominatim)