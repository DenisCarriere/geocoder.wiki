# Reverse

The term geocoding generally refers to translating a human-readable address into
a location on a map. The process of doing the opposite, translating a location
on the map into a human-readable address, is known as reverse geocoding.
Using Geocoder you can retrieve Reverse's geocoded data from Google Geocoding API.

## Python Example

```python
>>> import geocoder
>>> g = geocoder.reverse(['lat','lng'])
>>> g.address
'453 Booth Street, Ottawa'
...
```

## Geocoder Attributes

* accuracy
* address
* bbox
* country
* county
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
* sublocality

## Parameters

* :param ``location``: Your search location you want geocoded.
* :param ``short_name``: (optional) if ``False`` will retrieve the results with Long names.

## References

* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [Google Geocoding API](https://developers.google.com/maps/documentation/geocoding/)

# Debug
## Connection
* URL: [Reverse](https://maps.googleapis.com/maps/api/geocode/json?latlng=45.4049053%2C-75.7077965&sensor=false)
* Status: OK
* Status Code: 200
* Parameter [latlng]: 45.4049053,-75.7077965
* Parameter [sensor]: false

## JSON Attributes
* status: OK
* neighborhood: Centretown West
* street_number: 455
* locality: Ottawa
* country: Canada
* route: Booth Street
* provider: Reverse
* location: [45.4049053, -75.7077965]
* county: Ottawa Division
* state: Ontario
* bbox: {'northeast': {'lat': 45.4061947802915, 'lng': -75.70626471970849}, 'southwest': {'lat': 45.4034968197085, 'lng': -75.7089626802915}}
* address: 455 Booth Street, Ottawa, ON K1R 7K9, Canada
* lat: 45.4048458
* lng: -75.7076137
* postal: K1R 7K9
* quality: street_address
* sublocality: Old City
* accuracy: ROOFTOP

## Provider's Attributes
* neighborhood: Centretown West
* country-long_name: Canada
* administrative_area_level_1-long_name: Ontario
* formatted_address: 455 Booth Street, Ottawa, ON K1R 7K9, Canada
* southwest-lat: 45.4034968197
* administrative_area_level_2-long_name: Ottawa Division
* street_number: 455
* locality: Ottawa
* locality-long_name: Ottawa
* political: CA
* southwest-lng: -75.7089626803
* location-lng: -75.7076137
* neighborhood-long_name: Centretown West
* status: OK
* political-long_name: Canada
* types_street_address: True
* northeast-lng: -75.7062647197
* street_number-long_name: 455
* postal_code-long_name: K1R 7K9
* types: street_address
* sublocality-long_name: Old City
* northeast-lat: 45.4061947803
* country: CA
* route: Booth St
* location-lat: 45.4048458
* geometry-location_type: ROOFTOP
* administrative_area_level_2: Ottawa Division
* administrative_area_level_1: ON
* route-long_name: Booth Street
* postal_code: K1R 7K9
* sublocality: Old City
455 Booth Street, Ottawa, ON K1R 7K9, Canada