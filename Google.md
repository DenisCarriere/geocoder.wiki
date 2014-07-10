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
* URL: [Google](https://maps.googleapis.com/maps/api/geocode/json?sensor=false&address=Ottawa%2C+ON)
* Status: OK
* Status Code: 200
* Parameter [sensor]: false
* Parameter [address]: Ottawa, ON

## JSON Attributes
* status: OK
* locality: Ottawa
* country: CA
* provider: Google
* location: Ottawa, ON
* county: Ottawa Division
* state: ON
* bbox: {'northeast': {'lat': 45.5375801, 'lng': -75.2465979}, 'southwest': {'lat': 44.962733, 'lng': -76.3539158}}
* address: Ottawa, ON, Canada
* lat: 45.4215296
* lng: -75.6971931
* quality: locality
* accuracy: APPROXIMATE

## Provider's Attributes
* results-formatted_address: Ottawa, ON, Canada
* country-long_name: Canada
* administrative_area_level_1-long_name: Ontario
* southwest-lat: 44.962733
* administrative_area_level_2-long_name: Ottawa Division
* locality: Ottawa
* locality-long_name: Ottawa
* political: CA
* southwest-lng: -76.3539158
* location-lng: -75.6971931
* status: OK
* types_political: True
* types_locality: True
* political-long_name: Canada
* northeast-lng: -75.2465979
* types: locality
* northeast-lat: 45.5375801
* country: CA
* location-lat: 45.4215296
* geometry-location_type: APPROXIMATE
* administrative_area_level_2: Ottawa Division
* administrative_area_level_1: ON