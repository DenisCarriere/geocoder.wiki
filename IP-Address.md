# IP Address

MaxMind's GeoIP2 products enable you to identify the location, 
organization, connection speed, and user type of your Internet 
visitors. The GeoIP2 databases are among the most popular and 
accurate IP geolocation databases available.
Using Geocoder you can retrieve Maxmind's geocoded data from MaxMind's GeoIP2.

## Python Example

```python
>>> import geocoder
>>> g = geocoder.ip('199.7.157.0')
>>> g.latlng
[45.413140, -75.656703]
>>> g.city
'Toronto'
...
```

To retrieve your own IP address, simply have `'me'` as the input.

```python
>>> import geocoder
>>> g = geocoder.ip('me')
>>> g.latlng
[45.413140, -75.656703]
>>> g.ip
'199.7.157.0'
...
```

## Geocoder Attributes

```
g.address      g.debug        g.isp          g.ok           g.status
g.api          g.domain       g.json         g.params       g.status_code
g.city         g.geometry     g.lat          g.parse        g.url
g.content      g.headers      g.latlng       g.postal       g.wkt
g.continent    g.help         g.lng          g.provider     g.x
g.country      g.ip           g.location     g.state        g.y
```

## Parameters

* :param location: Your search IP Address you want geocoded.
* :param location: (optional) `'me'` will return your current IP address's location.

## References

* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [MaxMind's GeoIP2](https://www.maxmind.com/en/geolocation_landing)