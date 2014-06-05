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
http://127.0.0.1:5000/geocoder/Ottawa
```

## Your JSON results

```json
{
  "address": "Ottawa, ON, Canada", 
  "bbox": {
    "northeast": {
      "lat": 45.5375801, 
      "lng": -75.2465979
    }, 
    "southwest": {
      "lat": 44.962733, 
      "lng": -76.3539158
    }
  }, 
  "country": "CA", 
  "division": "Ottawa Division", 
  "lat": 45.4215296, 
  "lng": -75.69719309999999, 
  "locality": "Ottawa", 
  "location": "Ottawa", 
  "ok": true, 
  "provider": "Google", 
  "quality": "APPROXIMATE", 
  "state": "ON", 
  "status": "OK"
}
```