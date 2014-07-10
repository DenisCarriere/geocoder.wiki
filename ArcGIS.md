# ArcGIS

The World Geocoding Service finds addresses and places in all supported countries
from a single endpoint. The service can find point locations of addresses,
business names, and so on.  The output points can be visualized on a map,
inserted as stops for a route, or loaded as input for a spatial analysis.
an address, retrieving imagery metadata, or creating a route.
Using Geocoder you can retrieve ArcGIS's geocoded data from ArcGIS REST API.

## Python Example

```python
>>> import geocoder # pip install geocoder
>>> g = geocoder.arcgis('<address>')
>>> g.lat, g.lng
45.413140 -75.656703
...
```

## Geocoder Attributes

* address
* bbox
* lat
* lng
* location
* provider
* quality
* status

## Parameters

* :param ``location``: Your search location you want geocoded.

## References

* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [ArcGIS REST API](https://developers.arcgis.com/rest/geocode/api-reference/geocoding-find.htm)

# Debug
## Connection
* URL: [Arcgis](http://geocode.arcgis.com/arcgis/rest/services/World/GeocodeServer/find?text=453+Booth%2C+Ottawa%2C+ON&maxLocations=1&f=json)
* Status: OK
* Status Code: 200
* Parameter [text]: 453 Booth, Ottawa, ON
* Parameter [maxLocations]: 1
* Parameter [f]: json

## JSON Attributes
* status: OK
* address: 453 Booth St, Ottawa, Ontario, K1R
* location: 453 Booth, Ottawa, ON
* provider: ArcGIS
* lat: 45.404849099
* lng: -75.707731986
* quality: PointAddress
* bbox: {'northeast': {'lat': 45.405849, 'lng': -75.706733}, 'southwest': {'lat': 45.403849, 'lng': -75.708733}}

## Provider's Attributes
* attributes-Score: 89.92
* spatialReference-wkid: 4326
* extent-ymax: 45.405849
* extent-xmax: -75.706733
* extent-ymin: 45.403849
* spatialReference-latestWkid: 4326
* geometry-y: 45.404849099
* geometry-x: -75.707731986
* locations-name: 453 Booth St, Ottawa, Ontario, K1R
* attributes-Addr_Type: PointAddress
* extent-xmin: -75.708733