## Canada Postal Code
Retrieves geocoding data from Canada Post's data using the Address Complete API.

**GEO Warning** Canada Post data does not contain any coordinates (Lat/Lng).

```python
>>> import geocoder
>>> g = geocoder.canadapost('453 Booth Street, Ottawa ON')
>>> g.postal
'K1R 7K9'
>>> g.street_number
'453'
>>> g.street_name
'Booth St'
...
```
## USA Address

To use a different country, simply add the **country name**  or **ISO country code** to the search request.

```python
>>> import geocoder
>>> g = geocoder.canadapost('843 Burg St, Granville, OH', country='USA')
>>> g.postal
'43023-1079'
...
```

## API Key
If you have your own API key and want to use this python module, you can include it in the parameters.

```python
>>> import geocoder
>>> g = geocoder.canadapost(<address>, key='XXXX-XXXX-XXXX-XXXX')
...
```