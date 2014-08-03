# Google

Geocoding is the process of converting addresses (like "1600 Amphitheatre Parkway, 
Mountain View, CA") into geographic coordinates (like latitude 37.423021 and 
longitude -122.083739), which you can use to place markers or position the map.
Using Geocoder you can retrieve Google's geocoded data from Google Geocoding API.

## Python Example

```python
>>> import geocoder # pip install geocoder
>>> g = geocoder.google('<address>')
>>> g.lat, g.lng
45.413140 -75.656703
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

* :param location: Your search location you want geocoded.
* :param short_name: (optional) if ``False`` will retrieve the results with Long names.

## References

* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [Google Geocoding API](https://developers.google.com/maps/documentation/geocoding/)

# Debug
## Connection
* URL: [Google](https://maps.googleapis.com/maps/api/geocode/json?sensor=false&address=453+Booth+Street%2C+Ottawa)
* Status: OK
* Status Code: 200
* Parameter [sensor]: false
* Parameter [address]: 453 Booth Street, Ottawa

## JSON Attributes
* status: OK
* neighborhood: Centretown West
* street_number: 453
* locality: Ottawa
* country: CA
* route: Booth St
* provider: Google
* location: 453 Booth Street, Ottawa
* county: Ottawa Division
* state: ON
* bbox: {'northeast': {'lat': 45.4062517802915, 'lng': -75.7064560697085}, 'southwest': {'lat': 45.40355381970851, 'lng': -75.7091540302915}}
* address: 453 Booth Street, Ottawa, ON K1R 7K9, Canada
* lat: 45.4049053
* lng: -75.7077965
* postal: K1R 7K9
* quality: street_address
* wkt: {'polygon': 'POLYGON((-75.7064560697 45.4062517803, -75.7064560697 45.4035538197, -75.7091540303 45.4035538197, -75.7091540303 45.4062517803, -75.7064560697 45.4062517803))', 'point': 'POINT(-75.7077965 45.4049053)'}
* sublocality: Old City
* accuracy: RANGE_INTERPOLATED

## Provider's Attributes
* neighborhood: Centretown West
* country-long_name: Canada
* administrative_area_level_1-long_name: Ontario
* formatted_address: 453 Booth Street, Ottawa, ON K1R 7K9, Canada
* southwest-lat: 45.4035538197
* administrative_area_level_2-long_name: Ottawa Division
* street_number: 453
* locality: Ottawa
* locality-long_name: Ottawa
* political: CA
* southwest-lng: -75.7091540303
* location-lng: -75.7077965
* political-long_name: Canada
* administrative_area_level_2: Ottawa Division
* status: OK
* sublocality_level_1: Old City
* types_street_address: True
* northeast-lng: -75.7064560697
* street_number-long_name: 453
* postal_code-long_name: K1R 7K9
* types: street_address
* sublocality-long_name: Old City
* northeast-lat: 45.4062517803
* sublocality_level_1-long_name: Old City
* country: CA
* route: Booth St
* location-lat: 45.4049053
* geometry-location_type: RANGE_INTERPOLATED
* neighborhood-long_name: Centretown West
* administrative_area_level_1: ON
* route-long_name: Booth Street
* postal_code: K1R 7K9
* sublocality: Old City