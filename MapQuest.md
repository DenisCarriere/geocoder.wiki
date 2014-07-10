# MapQuest

The geocoding service enables you to take an address and get the 
associated latitude and longitude. You can also use any latitude 
and longitude pair and get the associated address. Three types of 
geocoding are offered: address, reverse, and batch.
Using Geocoder you can retrieve MapQuest's geocoded data from Geocoding Service.

## Python Example

```python
>>> import geocoder # pip install geocoder
>>> g = geocoder.mapquest('<address>')
>>> g.lat, g.lng
45.413140 -75.656703
...
```

## Geocoder Attributes

* address
* country
* lat
* lng
* locality
* location
* postal
* provider
* quality
* state
* status

## Parameters

* :param ``location``: Your search location you want geocoded.

## References

* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [Geocoding Service](http://www.mapquestapi.com/geocoding/)

# Debug
## Connection
* URL: [Mapquest](http://www.mapquest.ca/_svc/searchio?action=search&query0=453+Booth+Street%2C+Ottawa&thumbMaps=false&page=0&maxResults=1)
* Status: OK
* Status Code: 200
* Parameter [action]: search
* Parameter [query0]: 453 Booth Street, Ottawa
* Parameter [thumbMaps]: false
* Parameter [page]: 0
* Parameter [maxResults]: 1

## JSON Attributes
* status: OK
* locality: Ottawa
* country: Canada
* provider: MapQuest
* state: Ontario
* location: 453 Booth Street, Ottawa
* address: 453 Booth St, Ottawa, ON K1R
* lat: 45.404795
* lng: -75.707733
* postal: K1R
* quality: ADDRESS

## Provider's Attributes
* inputQuery-domain: www.mapquest.ca
* latLng-lat: 45.404795
* address-street: 453 Booth St
* displayLatLng-lng: -75.707733
* latLng-lng: -75.707733
* UUID: 31f0b04d-bf04-4a1a-8775-14dd5eb70c72
* address-regionLong: Ontario
* address-countryLong: Canada
* placesAtThisLocation-id: 280766251
* address-singleLineAddress: 453 Booth St, Ottawa, ON K1R
* address-country: CA
* mostPopularCategory: Insulation Contractors-Cold & Heat
* categories-code: 174205
* placesAtThisLocation-score: 0.8
* placesAtThisLocation-phoneNumber: (613) 233-2448
* inputQuery-query: 453 Booth Street, Ottawa
* sources-0-id: 629067617
* address-locality: Ottawa
* type: s
* categories-name: Insulation Contractors-Cold & Heat
* sources-1-id: 280766251
* address-adminArea: Ottawa
* sources-1-vendor: 68
* sources-0-vendor: 59
* address-quality: ADDRESS
* address-postalCode: K1R
* address-geocodeQualityCode: L1AAA
* address-region: ON
* placesAtThisLocation-name: Bair-Bair Construction Ltd.
* inputQuery-locale: en
* status: RESOLVED
* inputQuery-searchType: onMap
* inputQuery-geocodeable: True
* displayLatLng-lat: 45.404795