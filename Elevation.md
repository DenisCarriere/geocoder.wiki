# Elevation

The Elevation API provides elevation data for all locations on the surface of the
earth, including depth locations on the ocean floor (which return negative values).
In those cases where Google does not possess exact elevation measurements at the
precise location you request, the service will interpolate and return an averaged
value using the four nearest locations.

Using Geocoder you can retrieve Elevation's geocoded data from Google Elevevation API.

## Python Example

```python
>>> import geocoder
>>> g = geocoder.elevation('<address or [lat,lng]>')
>>> g.meters
48.5
...
```

## Geocoder Attributes

* address
* elevation
* feet
* lat
* lng
* location
* meters
* provider
* resolution
* status

## Parameters

* :param ``location``: Your search location you want geocoded.
* :param ``location``: (input) can be specified as [lat, lng].

## References

* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [Google Elevevation API](https://developers.google.com/maps/documentation/elevation/)

# Debug
## Connection
* URL: [Elevation](https://maps.googleapis.com/maps/api/elevation/json?locations=45.5375801%2C-75.2465979)
* Status: OK
* Status Code: 200
* Parameter [locations]: 45.5375801,-75.2465979

## JSON Attributes
* status: OK
* elevation: 48.4973945618
* provider: Elevation
* feet: 159.1
* meters: 48.5
* location: [45.5375801, -75.2465979]
* address: 48.5m
* lat: 45.5375801
* lng: -75.2465979
* resolution: 38.2

## Provider's Attributes
* status: OK
* results-elevation: 48.4973945618
* results-resolution: 38.1758079529
* location-lng: -75.2465979
* location-lat: 45.5375801