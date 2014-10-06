# Google

Geocoding is the process of converting addresses (like "1600 Amphitheatre Parkway, 
Mountain View, CA") into geographic coordinates (like latitude 37.423021 and 
longitude -122.083739), which you can use to place markers or position the map.
Using Geocoder you can retrieve google's geocoded data from Google Geocoding API.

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
* country
* county
* error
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
* subpremise

## Parameters

* :param ``location``: Your search location you want geocoded.
* :param ``short_name``: (optional) if ``False`` will retrieve the results with Long names.

## References

* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [Google Geocoding API](https://developers.google.com/maps/documentation/geocoding/)

# Debug
## Connection
* URL: [Google](https://maps.googleapis.com/maps/api/geocode/json?sensor=false&address=10+West+10th+Street+%2310%2C+New+York%2C+NY+10011%2C+USA)
* Status: OK
* Status Code: 200
* Parameter [sensor]: false
* Parameter [address]: 10 West 10th Street #10, New York, NY 10011, USA

## JSON Attributes
* status: OK
* neighborhood: Lower Manhattan
* street_number: 10
* locality: New York
* country: US
* route: W 10th St
* provider: google
* county: New York County
* state: NY
* location: 10 West 10th Street #10, New York, NY 10011, USA
* address: 10 West 10th Street #10, New York, NY 10011, USA
* lat: 40.733542
* subpremise: 10
* lng: -73.996326
* postal: 10011
* quality: subpremise
* sublocality: Manhattan
* accuracy: ROOFTOP

## Provider's Attributes
* neighborhood: Lower Manhattan
* country-long_name: United States
* administrative_area_level_1-long_name: New York
* formatted_address: 10 West 10th Street #10, New York, NY 10011, USA
* southwest-lat: 40.7321930197
* subpremise-long_name: 10
* street_number: 10
* locality: New York
* subpremise: 10
* locality-long_name: New York
* political: US
* southwest-lng: -73.9976749803
* location-lng: -73.996326
* political-long_name: United States
* partial_match: True
* administrative_area_level_2: New York County
* status: OK
* administrative_area_level_2-long_name: New York County
* sublocality_level_1: Manhattan
* types_subpremise: True
* northeast-lng: -73.9949770197
* street_number-long_name: 10
* postal_code-long_name: 10011
* types: subpremise
* sublocality-long_name: Manhattan
* northeast-lat: 40.7348909803
* sublocality_level_1-long_name: Manhattan
* country: US
* route: W 10th St
* location-lat: 40.733542
* geometry-location_type: ROOFTOP
* neighborhood-long_name: Lower Manhattan
* administrative_area_level_1: NY
* route-long_name: West 10th Street
* postal_code: 10011
* sublocality: Manhattan