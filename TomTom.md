# TomTom

The Geocoding API gives developers access to TomTom’s first class geocoding service. 
Developers may call this service through either a single or batch geocoding request.
This service supports global coverage, with house number level matching in over 50 countries,
and address point matching where available.
Using Geocoder you can retrieve TomTom's geocoded data from Geocoding API.

## Python Example

```python
>>> import geocoder # pip install geocoder
>>> g = geocoder.tomtom('<address>')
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
* route
* state
* status
* street_number

## Parameters

* :param ``location``: Your search location you want geocoded.
* :param ``key``: (optional) use your own API Key from TomTom.

## References

* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [Geocoding API](http://developer.tomtom.com/products/geocoding_api)

# Debug
## Connection
* URL: [Tomtom](https://api.tomtom.com/lbs/geocoding/geocode?query=453+Booth+Street%2C+Ottawa&key=95kjrqtpzv39ujcxfyr57wz3&maxResults=1&format=json)
* Status: OK
* Status Code: 200
* Parameter [query]: 453 Booth Street, Ottawa
* Parameter [maxResults]: 1
* Parameter [key]: 95kjrqtpzv39ujcxfyr57wz3
* Parameter [format]: json

## JSON Attributes
* status: OK
* street_number: 453
* locality: Ottawa
* country: Canada
* route: Booth St
* provider: TomTom
* state: Ontario
* location: 453 Booth Street, Ottawa
* address: 453 Booth St, Ottawa, Ontario K1R, CA
* lat: 45.404844
* lng: -75.707763
* postal: K1R
* quality: addresspoint

## Provider's Attributes
* geoResult-type: addresspoint
* geoResult-confidence: 0.16440447
* geoResult-houseNumber: 453
* geoResult-longitude: -75.707763
* geoResult-heightMeters: 1
* geoResponse-debugInformation: {Database revision=205242, Index Revision=205242, Duration of Database Search=23, Duration of Index Search=6}
* geoResult-isCensusMicropolitanFlag: False
* geoResponse-version: 1.14.1
* status-1-status: MATCH
* status-1-info: FTX
* geoResponse-svnRevision: 208250
* status-0-info: NND
* geoResult-city: Ottawa
* status-0-status: NOPOCMATCH
* geoResult-postcode: K1R
* geoResult-country: Canada
* geoResponse-duration: 30
* geoResult-state: Ontario
* geoResult-widthMeters: 1
* geoResponse-consolidatedMaps: [Consolidated(205242), LBS_EU_region_CE_Europe(5301), LBS_region_Asia(5301), LBS_EU_region_Scandinavia(5301), LBS_region_India(5301), LBS_EU_region_Iberia(5301), LBS_region_Middle_East(5301), LBS_EU_region_Germany(5301), LBS_EU_region_Russia(5301), LBS_region_South_America(5301), LBS_region_Africa(5301), LBS_EU_region_France(5301), LBS_region_Egypt(5301), LBS_region_New_Zealand(5301), LBS_NA_region_Canada(5301), LBS_EU_region_ACH(5301), LBS_region_Australia(5301), LBS_EU_region_Italy(5301), LBS_region_Caribbean(5301), LBS_EU_UK_Ireland(5301), LBS_EU_region_SE_Europe(5301), LBS_NA_Mexico(5301), LBS_region_Vietnam(5301), LBS_EU_region_Benelux(5301), LBS_NA_USA(5331), LBS_connect(5301)]
* geoResult-mapName: TomTomMap
* geoResult-score: 1.0
* geoResult-latitude: 45.404844
* geoResult-iteration: 0
* geoResult-formattedAddress: 453 Booth St, Ottawa, Ontario K1R, CA
* geoResult-street: Booth St
* geoResult-geohash: f244m1xq3k2k
* geoResult-countryISO3: CAN
* geoResponse-count: 1