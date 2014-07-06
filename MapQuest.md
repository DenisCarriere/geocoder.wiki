# MapQuest

The geocoding service enables you to take an address and get the 
associated latitude and longitude. You can also use any latitude 
and longitude pair and get the associated address. Three types of 
geocoding are offered: address, reverse, and batch.
Using Geocoder you can retrieve MapQuest's geocoded data from Geocoding Service.

## Python Example

```python
>>> import geocoder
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
* rating: None
* referenceId: None
* inputQuery-page: 0
* sources: None
* inputQuery-shapePoints: None
* distanceFromUserHome: 0
* inputQuery-charFilter: None
* inputQuery-routeSessionId: None
* title: None
* inputQuery-domain: www.mapquest.ca
* latLng-lat: 45.404795
* reservationUrl: 
* csId: None
* address-street: 453 Booth St
* displayLatLng-lng: -75.707733
* inputQuery-searchTerm: 
* inputQuery-latchQuery: None
* couponUrl: None
* latLng-lng: -75.707733
* inputQuery-bestFitIndex: None
* UUID: 50e0d003-fb16-4fd1-9646-cb6c2d620881
* inputQuery-displayQuery: 
* name: None
* address-regionLong: Ontario
* address-countryLong: Canada
* notes: None
* featBizCategory: None
* inputQuery-userHome: None
* placesAtThisLocation-id: 280766251
* inputQuery-sortType: None
* bidToken: None
* branding: None
* yextUrl: None
* inputQuery-mapState: None
* featBizCitySearchInfo: None
* idSearchLocation: False
* inputQuery-position: 0
* address-singleLineAddress: 453 Booth St, Ottawa, ON K1R
* yextTag: None
* menuUrl: 
* inputQuery-mostPopularCategory: None
* address-country: CA
* mostPopularCategory: Insulation Contractors-Cold & Heat
* thumbnail: None
* inputQuery-showDetails: False
* categories-code: 174205
* inputQuery-routeContext: None
* inputQuery-queryType: None
* inputQuery-latch: False
* inputQuery-categories: None
* inputQuery-hotelPrice: None
* placesAtThisLocation-score: 0.8
* inputQuery-inflectionPointIndex: None
* search: None
* numberOfRatings: None
* airport: False
* inputQuery-categoryIds: None
* bullets: None
* placesAtThisLocation-phoneNumber: (613) 233-2448
* inputQuery-query: 453 Booth Street, Ottawa
* inputQuery-sortDirection: None
* ambiguousResults: None
* placesAtThisLocation-branding: 
* visible: False
* toBeFormatted: False
* message: None
* sources-0-id: 629067617
* inputQuery-units: None
* unresolvedLocations: None
* hotelHighPrice: None
* inputQuery-gasPriceType: None
* address-locality: Ottawa
* inputQuery-total: 0
* placesPageURL: None
* type: s
* website: 
* address-countryCode: None
* categories-name: Insulation Contractors-Cold & Heat
* sources-1-id: 280766251
* address-adminArea: Ottawa
* phone: None
* teaser: 
* sources-1-vendor: 68
* sources-0-vendor: 59
* distance: None
* address-approximate: False
* address-quality: ADDRESS
* gasPrices: None
* inputQuery-sourcevendor: None
* address-postalCode: K1R
* address-geocodeQualityCode: L1AAA
* inputQuery-filter: None
* address-region: ON
* id: 
* placesAtThisLocation-name: Bair-Bair Construction Ltd.
* inputQuery-osmFeatureType: None
* inputQuery-locale: en
* legDistance: None
* status: RESOLVED
* hotelLowPrice: None
* displayOffset: None
* inputQuery-navSicsName: None
* inputQuery-hits: 0
* routeDistance: None
* inputQuery-navSicsCode: None
* inputQuery-searchType: onMap
* inputQuery-geocodeable: True
* inputQuery-searchAroundLocation: None
* errorId: None
* inputQuery-distanceFrom: None
* position: 0
* displayLatLng-lat: 45.404795
* seoOverrides: None