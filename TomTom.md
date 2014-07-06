# TomTom

The Geocoding API gives developers access to TomTom’s first class geocoding service. Developers may call this service through either a single or batch geocoding request. This service supports global coverage, with house number level matching in over 50 countries, and address point matching where available. Using Geocoder you can retrieve TomTom's geocoded data from Geocoding API.

## Python Example

```python
>>> import geocoder
>>> g = geocoder.tomtom(<address>)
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

## References

* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [Geocoding API](http://developer.tomtom.com/products/geocoding_api)

# Debug
## Connection
* URL: [Tomtom](https://api.tomtom.com/lbs/geocoding/geocode?query=Booth+Street%2C+Ottawa&key=95kjrqtpzv39ujcxfyr57wz3&maxResults=1&format=json)
* Status: OK
* Status Code: 200
* Parameter [query]: Booth Street, Ottawa
* Parameter [maxResults]: 1
* Parameter [key]: 95kjrqtpzv39ujcxfyr57wz3
* Parameter [format]: json

## JSON Attributes
* status: OK
* locality: Ottawa
* country: Canada
* route: Booth St
* provider: TomTom
* state: Ontario
* location: Booth Street, Ottawa
* address: Booth St, Ottawa, Ontario K1A, CA
* lat: 45.4102132
* lng: -75.7110024
* postal: K1A
* quality: street

## Provider's Attributes
* geoResult-type: street
* geoResult-confidence: 0.16170211
* geoResponse-version: 1.14.1
* geoResult-longitude: -75.7110024
* geoResult-heightMeters: 1
* geoResponse-debugInformation: {Database revision=205242, Index Revision=205242, Duration of Database Search=25, Duration of Index Search=2}
* geoResult-isCensusMicropolitanFlag: False
* status-1-status: MATCH
* status-1-info: FTX
* geoResponse-svnRevision: 208250
* status-0-info: NND
* geoResult-city: Ottawa
* status-0-status: NOPOCMATCH
* geoResult-postcode: K1A
* geoResult-country: Canada
* geoResponse-duration: 27
* geoResult-state: Ontario
* geoResult-widthMeters: 1
* geoResponse-consolidatedMaps: [Consolidated(205242), LBS_EU_region_CE_Europe(5301), LBS_region_Asia(5301), LBS_EU_region_Scandinavia(5301), LBS_region_India(5301), LBS_EU_region_Iberia(5301), LBS_region_Middle_East(5301), LBS_EU_region_Germany(5301), LBS_EU_region_Russia(5301), LBS_region_South_America(5301), LBS_region_Africa(5301), LBS_EU_region_France(5301), LBS_region_Egypt(5301), LBS_region_New_Zealand(5301), LBS_NA_region_Canada(5301), LBS_EU_region_ACH(5301), LBS_region_Australia(5301), LBS_EU_region_Italy(5301), LBS_region_Caribbean(5301), LBS_EU_UK_Ireland(5301), LBS_EU_region_SE_Europe(5301), LBS_NA_Mexico(5301), LBS_region_Vietnam(5301), LBS_EU_region_Benelux(5301), LBS_NA_USA(5331), LBS_connect(5301)]
* geoResult-mapName: TomTomMap
* geoResult-score: 1.0
* geoResult-latitude: 45.4102132
* geoResult-iteration: 0
* geoResult-formattedAddress: Booth St, Ottawa, Ontario K1A, CA
* geoResult-street: Booth St
* geoResult-geohash: f244m4svtv2c
* geoResult-countryISO3: CAN
* geoResponse-count: 1