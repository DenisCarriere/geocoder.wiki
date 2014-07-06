# CanadaPost

The next generation of address finders, AddressComplete uses intelligent, fast
searching to improve data accuracy and relevancy. Simply start typing a business
name, address or Postal Code and AddressComplete will suggest results as you go.
Using Geocoder you can retrieve CanadaPost's geocoded data from Addres Complete API.

## Python Example

```python
>>> import geocoder
>>> g = geocoder.canadapost('<address>')
>>> g.postal
'K1R 7K9'
...
```

## Geocoder Attributes

* address
* api_key
* country
* country_code
* error
* key
* locality
* location
* ok
* postal
* provider
* quality
* route
* state
* status
* street_number

## Parameters

* :param ``location``: Your search location you want geocoded.
* :param ``key``: (optional) use your own API Key from CanadaPost Address Complete.

## References

* [GitHub Repo](https://github.com/DenisCarriere/geocoder)
* [GitHub Wiki](https://github.com/DenisCarriere/geocoder/wiki)
* [Addres Complete API](https://www.canadapost.ca/pca/)

# Debug
## Connection
* URL: [Canadapost](https://ws1.postescanada-canadapost.ca/AddressComplete/Interactive/RetrieveFormatted/v2.00/json3ex.ws?Id=CAN%7CPR%7CX225735726%7CE%7C0%7C0&Key=ea98-jc42-tf94-jk98)
* Status: OK
* Status Code: 200
* Parameter [Id]: CAN|PR|X225735726|E|0|0
* Parameter [Key]: ea98-jc42-tf94-jk98

## JSON Attributes
* status: OK
* postal: K1R 7K9
* ok: True
* street_number: 453
* locality: Ottawa
* country: Canada
* route: Booth St
* address: 453 Booth St
* provider: CanadaPost
* state: Ontario
* location: 453 Booth Street, Ottawa
* country_code: CAN
* error: ERROR - Unknown
* api_key: ea98-jc42-tf94-jk98
* quality: Residential

## Provider's Attributes
* DomesticId: 3147811
* City: Ottawa
* Line1: 453 Booth St
* Label: 453 Booth St

Ottawa ON K1R 7K9
Canada
* PostalCode: K1R 7K9
* Type: Residential
* BuildingNumber: 453
* CountryIso3: CAN
* Street: Booth St
* Province: ON
* DataLevel: Premise
* ProvinceName: Ontario
* Language: ENG
* CountryIso2: CA
* LanguageAlternatives: ENG,FRA
* CountryName: Canada
* ProvinceCode: ON
* CountryIsoNumber: 124
* Id: CAN|PR|X225735726|E|0|0