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
{
    "status": "OK", 
    "city": "Ottawa", 
    "ok": true, 
    "country": "Canada", 
    "provider": "ottawa", 
    "state": "Ontario", 
    "location": "1552 Payette dr.", 
    "address": "1552 PAYETTE DR, K1E1S9", 
    "lat": 45.470070495887775, 
    "lng": -75.49738874119588, 
    "postal": "K1E1S9", 
    "housenumber": 1552, 
    "accuracy": 100
}
```