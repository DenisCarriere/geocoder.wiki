# Geocoder.ca

Geocoder.ca - A Canadian and US location geocoder.
Using Geocoder you can retrieve Geolytica's geocoded data from Geocoder.ca.

## Python Example

```python
>>> import geocoder # pip install geocoder
>>> g = geocoder.geolytica('<address>')
>>> g.lat, g.lng
45.413140 -75.656703
...
```

## Geocoder Attributes

* address
* lat
* lng
* locality
* location
* postal
* provider
* route
* state
* status
* street_number

## References

* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [Geocoder.ca](http://geocoder.ca/?api=1)

# Debug
## Connection
* URL: [Geolytica](http://geocoder.ca/?locate=453+Booth+street%2C+Ottawa&geoit=XML)
* Status: OK
* Status Code: 200
* Parameter [locate]: 453 Booth street, Ottawa
* Parameter [geoit]: XML

## JSON Attributes
* status: OK
* street_number: 453
* locality: Ottawa
* route: BOOTH ST
* provider: Geolytica
* state: ON
* location: 453 Booth street, Ottawa
* address: 453 BOOTH ST, Ottawa
* lat: 45.404929
* lng: -75.707472
* postal: K1R6Z7

## Provider's Attributes
* geodata-postal: K1R6Z7
* standard-city: Ottawa
* geodata-longt: -75.707472
* standard-prov: ON
* geodata-latt: 45.404929
* standard-stnumber: 453
* standard-staddress: BOOTH ST