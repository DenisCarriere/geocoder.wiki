# IP Address

MaxMind's GeoIP2 products enable you to identify the location, 
organization, connection speed, and user type of your Internet 
visitors. The GeoIP2 databases are among the most popular and 
accurate IP geolocation databases available.
Using Geocoder you can retrieve Maxmind's geocoded data from MaxMind's GeoIP2.

## Python Example

```python
>>> import geocoder
>>> g = geocoder.maxmind(<address>)
>>> g.lat, g.lng
45.413140 -75.656703
...
```

## Geocoder Attributes

* address
* city
* continent
* country
* domain
* ip
* isp
* lat
* lng
* location
* postal
* provider
* state
* status

## Parameters

* :param location: Your search location you want geocoded.
* :param location: (optional) if left blank will return your current IP address's location.

## References

* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [MaxMind's GeoIP2](https://www.maxmind.com/en/geolocation_landing)

# Debug
## Connection
* URL: [Maxmind](https://www.maxmind.com/geoip/v2.0/city_isp_org/74.125.226.99?demo=1)
* Status: OK
* Status Code: 200
* Parameter [demo]: 1

## JSON Attributes
* status: OK
* city: Mountain View
* domain: 1e100.net
* isp: Google
* ip: 74.125.226.99
* address: Mountain View, California United States
* provider: Maxmind
* state: California
* location: 74.125.226.99
* country: United States
* lat: 37.4192
* lng: -122.0574
* postal: 94043
* continent: North America

## Provider's Attributes
* continent-code: NA
* subdivisions-geoname_id: 5332921
* location-longitude: -122.0574
* traits-ip_address: 74.125.226.99
* country-geoname_id: 6252001
* postal-code: 94043
* continent: North America
* city: Mountain View
* traits-autonomous_system_number: 15169
* subdivisions-iso_code: CA
* registered_country: United States
* traits-organization: Google
* traits-domain: 1e100.net
* registered_country-geoname_id: 6252001
* location-metro_code: 807
* continent-geoname_id: 6255149
* location-time_zone: America/Los_Angeles
* country-iso_code: US
* country: United States
* traits-autonomous_system_organization: Google Inc.
* subdivisions: California
* city-geoname_id: 5375480
* registered_country-iso_code: US
* traits-isp: Google
* location-latitude: 37.4192