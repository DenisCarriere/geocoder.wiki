# Bing

The Bing™ Maps REST Services Application Programming Interface (API)
provides a Representational State Transfer (REST) interface to
perform tasks such as creating a static map with pushpins, geocoding
an address, retrieving imagery metadata, or creating a route.
Using Geocoder you can retrieve Bing's geocoded data from Bing Maps REST Services.

## Python Example

```python
>>> import geocoder # pip install geocoder
>>> g = geocoder.bing('<address>')
>>> g.lat, g.lng
45.413140 -75.656703
...
```

## Geocoder Attributes

* accuracy
* address
* bbox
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

## Parameters

* :param location: Your search location you want geocoded.
* :param key: (optional) use your own API Key from Bing.

## References

* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [Bing Maps REST Services](http://msdn.microsoft.com/en-us/library/ff701714.aspx)

# Debug
## Connection
* URL: [Bing](http://dev.virtualearth.net/REST/v1/Locations?q=453+Booth+street%2C+Ottawa%2C+ON&maxResults=1&key=AtnSnX1rEHr3yTUGC3EHkD6Qi3NNB-PABa_F9F8zvLxxvt8A7aYdiG3bGM_PorOq)
* Status: OK
* Status Code: 200
* Parameter [q]: 453 Booth street, Ottawa, ON
* Parameter [key]: AtnSnX1rEHr3yTUGC3EHkD6Qi3NNB-PABa_F9F8zvLxxvt8A7aYdiG3bGM_PorOq
* Parameter [maxResults]: 1

## JSON Attributes
* status: OK
* locality: Ottawa
* country: Canada
* route: 453 Booth St
* provider: Bing
* location: 453 Booth street, Ottawa, ON
* state: ON
* bbox: {'northeast': {'lat': 45.4060543, 'lng': -75.7058726}, 'southwest': {'lat': 45.403806, 'lng': -75.7090749}}
* address: 453 Booth St, Ottawa, ON K1R 7K9, Canada
* lat: 45.4048309
* lng: -75.7077637
* postal: K1R 7K9
* quality: Address
* accuracy: Rooftop

## Provider's Attributes
* address-countryRegion: Canada
* address-postalCode: K1R 7K9
* geocodePoints-type: Point
* geocodePoints-calculationMethod: Rooftop
* usageTypes: Route
* resources-__type: Location:http://schemas.microsoft.com/search/local/ws/rest/v1
* resources-entityType: Address
* address-addressLine: 453 Booth St
* matchCodes: Good
* traceId: c258233b5486433d9ae2ed4d6cc96a81|CO30276301|02.00.162.2400|CO3SCH010265114, CO3SCH010265208, i-7162f57c.us-west-2b, CO3SCH010273844
* resources-confidence: High
* copyright: Copyright © 2014 Microsoft and its suppliers. All rights reserved. This API cannot be accessed and the content and any results may not be used, reproduced or transmitted in any manner without express written permission from Microsoft Corporation.
* brandLogoUri: http://dev.virtualearth.net/Branding/logo_powered_by.png
* address-locality: Ottawa
* coordinates-1: -75.7077637
* coordinates-0: 45.4048309
* statusDescription: OK
* address-formattedAddress: 453 Booth St, Ottawa, ON K1R 7K9, Canada
* resources-name: 453 Booth St, Ottawa, ON K1R 7K9, Canada
* address-adminDistrict: ON
* authenticationResultCode: ValidCredentials
* address-adminDistrict2: Ottawa
* point-type: Point
* bbox-0: 45.403806
* bbox-1: -75.7090749
* bbox-2: 45.4060543
* bbox-3: -75.7058726
* resourceSets-estimatedTotal: 1
* statusCode: 200