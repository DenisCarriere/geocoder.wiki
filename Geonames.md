# GeoNames

GeoNames is mainly using REST webservices. Find nearby postal codes / reverse geocoding
This service comes in two flavors.You can either pass the lat/long or a postalcode/placename.

Using Geocoder you can retrieve GeoNames's geocoded data from GeoNames REST Web Services.

## Python Example

```python
>>> import geocoder # pip install geocoder
>>> g = geocoder.geonames('<address>')
>>> g.lat, g.lng
45.413140 -75.656703
...
```

## Geocoder Attributes

* address
* country
* lat
* lng
* location
* population
* provider
* quality
* state
* status

## Parameters

* :param ``location``: Your search location you want geocoded.
* :param ``username``: (required) needs to be passed with each request.

## References

* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [GeoNames REST Web Services](http://www.geonames.org/export/web-services.html)

# Debug
## Connection
* URL: [Geonames](http://api.geonames.org/searchJSON?q=Ottawa%2C+Ontario&fuzzy=0.8&username=addxy&maxRows=1)
* Status: OK
* Status Code: 200
* Parameter [q]: Ottawa, Ontario
* Parameter [fuzzy]: 0.8
* Parameter [username]: addxy
* Parameter [maxRows]: 1

## JSON Attributes
* status: OK
* country: Canada
* provider: GeoNames
* state: Ontario
* location: Ottawa, Ontario
* address: Ottawa
* lat: 45.41117
* lng: -75.69812
* quality: capital of a political entity
* population: 812129

## Provider's Attributes
* countryName: Canada
* countryId: 6251999
* name: Ottawa
* countryCode: CA
* geonameId: 6094817
* toponymName: Ottawa
* fclName: city, village,...
* adminCode1: 08
* fcode: PPLC
* lat: 45.41117
* totalResultsCount: 53
* lng: -75.69812
* adminName1: Ontario
* fcl: P
* fcodeName: capital of a political entity
* population: 812129