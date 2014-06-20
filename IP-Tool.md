# IP Tool

IP tool will return you a geocoded result of a specific IP address based 
on MaxMinds database, the accuracy is based on their ISP (Internet Service Provider).

Using **me** as the input will... you guessed it! Get your current IP address.

```python
>>> import geocoder
>>> g = geocoder.ip('199.7.XXX.XX')
#OR
>>> g = geocoder.ip('me')
>>> g.latlng
(43.6667, -79.4167)
...
```

## JSON output
By simply calling **g.json** you can retrieve a JSON object.

```python
{
'address': 'Toronto, Ontario Canada',
 'country': u'Canada',
 'ip': u'199.7.XXX.XX',
 'lat': 43.6667,
 'lng': -79.4167,
 'location': 'me',
 'ok': True,
 'provider': 'IP',
 'quality': u'Globalive Wireless Management Corp.',
 'state': u'Ontario',
 'status': 'OK',
 'url': u'https://www.maxmind.com/geoip/v2.0/city_isp_org/me?demo=1'
}
```