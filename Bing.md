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
* status: OK
* locality: Ottawa
* country: Canada
* route: 453 Booth St
* provider: Bing
* state: ON
* bbox: {'northeast': {'lat': 45.4060543, 'lng': -75.7058726}, 'southwest': {'lat': 45.403806, 'lng': -75.7090749}}
* address: 453 Booth St, Ottawa, ON K1R 7K9, Canada
* lat: 45.4048309
* lng: -75.7077637
* postal: K1R 7K9
* quality: Address
* location: 453 Booth st, Ottawa, ON

## References
* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [Bing Maps REST Services](http://msdn.microsoft.com/en-us/library/ff701714.aspx)