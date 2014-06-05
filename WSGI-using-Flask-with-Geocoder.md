# WSGI using Flask with Geocoder

## Setting up Flask

How to use Geocoder with a WSGI like Flask using JSON with UTF-8 encoding.

For more documentation on [Flask](http://flask.pocoo.org/)

```python
from flask import Flask, json, Response
import geocoder

app = Flask(__name__)

@app.route('/geocoder/<location>', methods=['POST','GET'])
def geocode(location):
    g = geocoder.google(location)
    resp = json.dumps(g.json, ensure_ascii=False, indent=' '*4)
    mimetype = "application/json; charset=UTF-8"

    return Response(response=resp, status=200, mimetype=mimetype)

if __name__ == "__main__":
    app.run()
```

## Using your web browser

Now you can few the results in your web browser by placing the location in the url like so:
```
http://127.0.0.1:5000/geocoder/Orleans Ottawa
```

## Your JSON results

```json
{
  "address": "Orléans, Ottawa, ON K1C, Canada",
  "bbox": {
    "northeast": {
      "lat": 45.4740329,
      "lng": -75.52648549999999
    },
    "southwest": {
      "lat": 45.458382,
      "lng": -75.55850029999999
    }
  },
  "country": "CA",
  "county": "Ottawa Division",
  "lat": 45.46620799999999,
  "lng": -75.5424929,
  "locality": "Ottawa",
  "location": "Orleans, Ottawa",
  "neighborhood": "Orléans",
  "ok": true,
  "postal": "K1C",
  "provider": "Google",
  "quality": "APPROXIMATE",
  "state": "ON",
  "status": "OK",
  "sublocality": "Gloucester"
}
```