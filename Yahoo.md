# Yahoo

Yahoo PlaceFinder is a geocoding Web service that helps developers make
their applications location-aware by converting street addresses or
place names into geographic coordinates (and vice versa).
Using Geocoder you can retrieve Yahoo's geocoded data from Yahoo BOSS Geo Services.

## Python Example

```python
>>> import geocoder # pip install geocoder
>>> g = geocoder.yahoo('<address>')
>>> g.lat, g.lng
45.413140 -75.656703
...
```

## Geocoder Attributes

* address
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

## Parameters

* :param ``location``: Your search location you want geocoded.

## References

* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [Yahoo BOSS Geo Services](https://developer.yahoo.com/boss/geo/)

# Debug
## Connection
* URL: [Yahoo](https://sgws2.maps.yahoo.com/FindLocation?q=453+Booth+street%2C+Ottawa%2C+ON&locale=en-CA&flags=J)
* Status: OK
* Status Code: 200
* Parameter [q]: 453 Booth street, Ottawa, ON
* Parameter [locale]: en-CA
* Parameter [flags]: J

## JSON Attributes
* status: OK
* neighborhood: West Centre Town-Little Italy-Civic
* street_number: 453
* locality: Ottawa
* country: Canada
* route: Booth St
* provider: Yahoo
* county: Ottawa
* state: Ontario
* location: 453 Booth street, Ottawa, ON
* address: 453 Booth St, Ottawa, ON K1R 7K9
* lat: 45.404831
* lng: -75.707764
* postal: K1R 7K9
* quality: POINT_ADDRESS

## Provider's Attributes
* neighborhood: West Centre Town-Little Italy-Civic
* house: 453
* ResultSet-ErrorMessage: No error
* county: Ottawa
* street: Booth St
* radius: 400
* ResultSet-Error: 0
* quality: 87
* @lang: en-US
* countrycode: CA
* woeid: 24010931
* line4: Canada
* line2: Ottawa, ON K1R 7K9
* line1: 453 Booth St
* state: Ontario
* ResultSet-@lang: en-US
* latitude: 45.404831
* hash: 095C96960ECCFE37
* city: Ottawa
* offsetlat: 45.40493
* statecode: ON
* ResultSet-Found: 1
* postal: K1R 7K9
* ResultSet-Quality: 87
* uzip: K1R 7K9
* ResultSet-Locale: en-CA
* country: Canada
* longitude: -75.707764
* offsetlon: -75.707474
* addressMatchType: POINT_ADDRESS
* woetype: 11
* ResultSet-@version: 2.0