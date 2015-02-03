[<< Back to Home](http://deniscarriere.github.io/geocoder/)

# OSM

Nominatim (from the Latin, 'by name') is a tool to search OSM data by name 
and address and to generate synthetic addresses of OSM points (reverse geocoding).
Using Geocoder you can retrieve OSM's geocoded data from Nominatim.

## Python Example

```python
>>> import geocoder # pip install geocoder
>>> g = geocoder.osm('<address>')
>>> g.lat, g.lng
45.413140 -75.656703
...
```

## Geocoder Attributes

* address
* bbox
* country
* lat
* lng
* locality
* location
* neighborhood
* postal
* provider
* quality
* route
* state
* status
* street_number
* suburb

## Parameters

* :param location: Your search location you want geocoded.

## References

* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [Nominatim](http://wiki.openstreetmap.org/wiki/Nominatim)

# Debug
## Connection
* URL: [Osm](http://nominatim.openstreetmap.org/search?q=453+Booth+Street%2C+Ottawa&limit=1&addressdetails=1&format=json)
* Status: OK
* Status Code: 200
* Parameter [q]: 453 Booth Street, Ottawa
* Parameter [addressdetails]: 1
* Parameter [limit]: 1
* Parameter [format]: json

## JSON Attributes
* status: OK
* neighborhood: Centretown
* street_number: 453
* locality: Ottawa
* country: Canada
* route: Booth Street
* provider: OSM
* suburb: Glebe
* state: Ontario
* bbox: {'northeast': {'lat': 45.4049186706543, 'lng': -75.7076110839844}, 'southwest': {'lat': 45.404914855957, 'lng': -75.7076187133789}}
* address: 453, Booth Street, Centretown, Glebe, Ottawa, Ontario, K1R6X6, Canada
* lat: 45.4049164875
* lng: -75.7076149625
* postal: K1R6X6
* quality: house
* location: 453 Booth Street, Ottawa

## Provider's Attributes
* place_id: 114794649
* address-neighbourhood: Centretown
* osm_id: 829651479
* display_name: 453, Booth Street, Centretown, Glebe, Ottawa, Ontario, K1R6X6, Canada
* address-country_code: ca
* lon: -75.7076149625
* address-postcode: K1R6X6
* address-country: Canada
* type: house
* address-state: Ontario
* importance: 0.421
* address-house_number: 453
* address-road: Booth Street
* licence: Data © OpenStreetMap contributors, ODbL 1.0. http://www.openstreetmap.org/copyright
* lat: 45.4049164875
* class: place
* boundingbox-1: 45.4049186706543
* boundingbox-0: 45.404914855957
* boundingbox-3: -75.7076110839844
* boundingbox-2: -75.7076187133789
* address-suburb: Glebe
* osm_type: node
* address-city: Ottawa