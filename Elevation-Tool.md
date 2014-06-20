# Elevation Tool

Elevation tool will return the Mean elevation above Sea Level in meters based
on Lat & Lng inputs or an address using Google's elevation API.

```python
>>> import geocoder
>>> latlng = (45.4215296, -75.6971931)
>>> g = geocoder.elevation(latlng)
#OR
>>> g = geocoder.elevation("Ottawa, ON")
>>> g.elevation
'71.8073501587'
...
```

## JSON output
By simply calling **g.json** you can retrieve a JSON object.

```python
{
'elevation': 71.8073501586914,
 'lat': 45.4215296,
 'lng': -75.6971931,
 'location': 'Ottawa, ON',
 'ok': True,
 'provider': 'Elevation Google',
 'quality': None,
 'resolution': 1.192993998527527,
 'status': u'OK',
 'url': u'http://maps.googleapis.com/maps/api/elevation/json?locations=45.4215296%2C-75.6971931'
}
```