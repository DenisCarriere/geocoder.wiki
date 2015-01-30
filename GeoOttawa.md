[<< Back to Home](https://github.com/DenisCarriere/geocoder/wiki/)

# GeoOttawa Provider

This data was collected in the field using GPS software on handheld computers. Not all information has been verified for accuracy and therefore should only be used in an advisory capacity. Forestry Services reserves the right to revise the data pursuant to further inspection/review. If you find any errors or omissions, please report them to 3-1-1. 

[GeoOttawa Map](http://maps.ottawa.ca/geoottawa/)

## Python Example

```python
>>> import geocoder
>>> g = geocoder.ottawa("453 Booth Street")
>>> g.json
...
```

## JSON Output

```json
{'accuracy': 100,
 'address': u'453 BOOTH ST, K1R7K9',
 'city': 'Ottawa',
 'country': 'Canada',
 'housenumber': 453,
 'lat': 45.40490114288874,
 'lng': -75.70755144879519,
 'location': '453 Booth Street',
 'ok': True,
 'postal': u'K1R7K9',
 'provider': 'ottawa',
 'state': 'Ontario',
 'status': 'OK'}
```