# Bing

The Bing™ Maps REST Services Application Programming Interface (API) provides a Representational State.

Transfer (REST) interface to perform tasks such as creating a static map with 

pushpins, geocoding an address, retrieving imagery metadata, or creating a route.

Using Geocoder you can retrieve Bing's geocoded data from Bing Maps REST Services.

## Python Example

```python
>>> import geocoder
>>> g = geocoder.bing(<address>)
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
* status_description

# DEBUG - Bing
## Connection
* URL: [Bing](http://dev.virtualearth.net/REST/v1/Locations?q=453+Booth+st%2C+Ottawa%2C+ON&maxResults=1&key=AtnSnX1rEHr3yTUGC3EHkD6Qi3NNB-PABa_F9F8zvLxxvt8A7aYdiG3bGM_PorOq)
* Status: OK
* Status Code: 200
* Parameter [q]: 453 Booth st, Ottawa, ON
* Parameter [key]: AtnSnX1rEHr3yTUGC3EHkD6Qi3NNB-PABa_F9F8zvLxxvt8A7aYdiG3bGM_PorOq
* Parameter [maxResults]: 1

## JSON Attributes
* Status: OK
* Status_Description: OK
* Locality: Ottawa
* Country: Canada
* Route: 453 Booth St
* Provider: Bing
* State: ON
* Location: 453 Booth st, Ottawa, ON
* Address: 453 Booth St, Ottawa, ON K1R 7K9, Canada
* Lat: 45.4048309
* Lng: -75.7077637
* Postal: K1R 7K9
* Quality: Address

## References
* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [Bing Maps REST Services](http://msdn.microsoft.com/en-us/library/ff701714.aspx)