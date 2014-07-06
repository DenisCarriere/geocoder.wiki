# TimeZone

The Time Zone API provides time offset data for locations on the surface of the earth.
Requesting the time zone information for a specific Latitude/Longitude pair will
return the name of that time zone, the time offset from UTC, and the Daylight Savings offset.
Using Geocoder you can retrieve TimeZone's geocoded data from Google Time Zone API.

## Python Example

```python
>>> import geocoder
>>> g = geocoder.timezone('<address or [lat,lng]>')
>>> g.timezone
'Eastern Daylight Time'
...
```

## Geocoder Attributes

* dst
* lat
* lng
* location
* provider
* status
* timestamp
* timezone
* timezone_id
* utc

## Parameters

* :param location: Your search location you want geocoded.
* :param timestamp: (optional) specifies the desired time as seconds

## References

* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [Google Time Zone API](https://developers.google.com/maps/documentation/timezone/)

# Debug
## Connection
* URL: [Timezone](https://maps.googleapis.com/maps/api/timezone/json?timestamp=1404669479.14&location=45.5375801%2C-75.2465979)
* Status: OK
* Status Code: 200
* Parameter [timestamp]: 1404669479.14
* Parameter [location]: 45.5375801,-75.2465979

## JSON Attributes
* status: OK
* timezone_id: America/Toronto
* location: [45.5375801, -75.2465979]
* provider: TimeZone
* lat: 45.5375801
* timezone: Eastern Daylight Time
* lng: -75.2465979

## Provider's Attributes
* status: OK
* dstOffset: 3600
* rawOffset: -18000
* timeZoneName: Eastern Daylight Time
* timeZoneId: America/Toronto