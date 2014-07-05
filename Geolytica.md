# Geolytica
Geocoder.ca - A Canadian and US location geocoder. Using Geocoder you can retrieve Geolytica's geocoded data from Geocoder.ca.

## Python Example

```python
>>> import geocoder
>>> g = geocoder.geolytica(<address>)
>>> g.lat, g.lng
45.413140 -75.656703
...
```

## Geocoder Attributes
* address
* lat
* lng
* postal
* street_number
* route
* locality
* state
* country

# DEBUG
## Connection
* URL: http://geocoder.ca/?locate=Ottawa&callback=results&geoit=XML
* Parameter: {'locate': 'Ottawa', 'callback': 'results', 'geoit': 'XML'}
* Status: OK
* Status Code: 200

## Attributes
* Address: Ottawa
* Latitude: 45.393348
* Longitude: -75.69561
* Postal: K1S4Y5
* Street Number: None
* Route: un-known
* Locality: Ottawa
* State: ON

## Content
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<geodata>
        <latt>45.393348</latt>
        <longt>-75.695610</longt>
     <postal>K1S4Y5</postal>
<standard>
<stnumber></stnumber><staddress>un-known</staddress><city>Ottawa</city><prov>ON</prov></standard>
</geodata>
```

## References
* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [Geocoder.ca](http://geocoder.ca/?api=1)