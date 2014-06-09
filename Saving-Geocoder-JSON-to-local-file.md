# Saving Geocoder JSON to local file

## The Simple way

A quick simple way to save your geocoder results to a local file is to use the **save** function from the geocoder once you have received the results. The default file extension is GeoJSON, a geo-enabled file format that can easily be imported into QuantumGIS.

```python
import geocoder

g = geocoder.bing('Ottawa, Ontario')
g.save('Ottawa.geojson')
g.save('Ottawa.json')
```


## The Python way

Want to change some settings of the save function and write your own python, here's an example to get you started.

```python
import json
import geocoder

g = geocoder.google(<location>)
with open(<filepath>, 'wb') as f:
    dump = json.dumps(g.json, ensure_ascii=False, indent=4)
    f.write(dump)
```

## JSON results

```json
{
    "status": "OK",
    "ok": true,
    "locality": "Ottawa",
    "url": "http://dev.virtualearth.net/REST/v1/Locations?q=Ottawa%2C+ON&
key=AtnSnX1rEHr3yTUGC3EHkD6Qi3NNB-PABa_F9F8zvLxxvt8A7aYdiG3bGM_PorOq&maxResults=1",
    "country": "Canada",
    "provider": "Bing",
    "state": "ON",
    "location": "Ottawa, ON",
    "address": "Ottawa, ON",
    "lat": 45.389198303222656,
    "lng": -75.68800354003906,
    "quality": "PopulatedPlace",
    "bbox": {
        "northeast": {
            "lat": 45.77197265625,
            "lng": -74.90253448486328
        },
        "southwest": {
            "lat": 45.07920837402344,
            "lng": -76.4996109008789
        }
    }
}
```

## GeoJSON

```json
{
    "geometry": {
        "type": "Point",
        "coordinates": [
            -75.68800354003906,
            45.389198303222656
        ]
    },
    "crs": {
        "type": "name",
        "properties": {
            "name": "urn:ogc:def:crs:OGC:1.3:CRS84"
        }
    },
    "type": "Feature",
    "bbox": [
        -76.4996109008789,
        45.07920837402344,
        -74.90253448486328,
        45.77197265625
    ],
    "properties": {
        "status": "OK",
        "ok": true,
        "locality": "Ottawa",
        "url": "http://dev.virtualearth.net/REST/v1/Locations?
q=Ottawa%2C+ON&key=AtnSnX1rEHr3yTUGC3EHkD6Qi3NNB-PABa_F9F8zvLxxvt8A7aYdiG3bGM_PorOq&maxResults=1",
        "country": "Canada",
        "provider": "Bing",
        "state": "ON",
        "location": "Ottawa, ON",
        "address": "Ottawa, ON",
        "lat": 45.389198303222656,
        "lng": -75.68800354003906,
        "quality": "PopulatedPlace",
        "bbox": {
            "northeast": {
                "lat": 45.77197265625,
                "lng": -74.90253448486328
            },
            "southwest": {
                "lat": 45.07920837402344,
                "lng": -76.4996109008789
            }
        }
    }
}
```