## Time Zone Tool

Timezone tool will retrieve the zone & offset of a desired location
using Google's Time Zone API.

The UTC (Coordinated Universal Time) and the DST (Daylight Savings Time)
results are in seconds.

```python
>>> import geocoder
>>> g = geocoder.timezone("Ottawa")
>>> g.timezone
Eastern Daylight Time
>>> g.timezone_id
America/Toronto
>>> g.utc
-18000
>>> g.dst
3600
...
```
## Change the Time stamp

You can can the timestamp to a particular date, for example March 8th, 2012 will be converted 
into seconds.

```python
>>> import geocoder
>>> g = geocoder.timezone("Ottawa", timestamp=1331161200) 
```

## JSON format
```python
>>> import geocoder
>>> g = geocoder.timezone("Ottawa")
>>> g.json
{'dst': 3600,
 'utc': -18000,
 'status': u'OK',
 'timezone': u'Eastern Daylight Time',
 'timezone_id': u'America/Toronto',
}
```

## More Info

For more information, please check out Google's [Time Zone API](https://developers.google.com/maps/documentation/timezone).