# HERE

Send a request to the geocode endpoint to find an address using a combination of
country, state, county, city, postal code, district, street and house number.
Using Geocoder you can retrieve geocoded data from the HERE Geocoder REST API.

## Python Example

```python
>>> import geocoder # pip install geocoder
>>> g = geocoder.here('Ottawa, Ontario')
45.413140 -75.656703
...
```
If you want to use your own `app_id` & `app_code`, you must register an app at the [HERE Developer](https://developer.here.com/geocoder).

```python
>>> g = geocoder.here('Ottawa, Ontario', 
                    app_id='<YOUR APP ID>',
                    app_code='<YOUR APP CODE>')
```

## Geocoder Attributes

* accuracy
* address
* bbox
* country
* county
* lat
* lng
* locality
* location
* neighborhood
* postal
* provider
* quality
* route
* state
* status
* street_number

## Parameters

* :param location: Your search location you want geocoded.
* :param app_code: (optional) use your own Application Code from Nokia.
* :param app_id: (optional) use your own Application ID from Nokia.

## References

* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [HERE Geocoding REST API](https://developer.here.com/rest-apis/documentation/geocoder)

# Debug
## Connection
* URL: [Nokia](http://geocoder.cit.api.here.com/6.2/geocode.json?searchtext=Kingston+Ontarioapp_id=DemoAppId01082013GAL&app_code=AJKnXv84fjrb0KIHawS0Tg&gen=8)
* Status: OK
* Status Code: 200
* Parameter [app_code]: AJKnXv84fjrb0KIHawS0Tg
* Parameter [searchtext]: Kingston Ontario
* Parameter [app_id]: DemoAppId01082013GAL
* Parameter [gen]: 4

## JSON Attributes
* status: OK
* locality: Kingston
* country: Canada
* provider: HERE
* county: Frontenac
* bbox: {'northeast': {'lat': 44.47977, 'lng': -76.23425}, 'southwest': {'lat': 44.17775, 'lng': -76.71257}}
* address: Kingston, ON, Canada
* lat: 44.23154
* lng: -76.47933
* postal: K7K
* quality: city
* location: Kingston Ontario

## Provider's Attributes
* Address-PostalCode: K7K
* Location-LocationId: TggJSPeA2V4ZAW6:L9L+ZB
* MetaInfo-Timestamp: 2014-07-06T04:19:45.681+0000
* NavigationPosition-Latitude: 44.23154
* BottomRight-Latitude: 44.17775
* Address-Label: Kingston, ON, Canada
* View-ViewId: 0
* DisplayPosition-Longitude: -76.47933
* StateName: Ontario
* DisplayPosition-Latitude: 44.23154
* Address-Country: CAN
* MatchQuality-State: 1.0
* Result-Relevance: 1.0
* Address-State: ON
* Location-LocationType: point
* Result-MatchLevel: city
* TopLeft-Latitude: 44.47977
* NavigationPosition-Longitude: -76.47933
* BottomRight-Longitude: -76.23425
* TopLeft-Longitude: -76.71257
* View-_type: SearchResultsViewType
* MatchQuality-City: 1.0
* CountryName: Canada
* Address-City: Kingston
* Address-County: Frontenac