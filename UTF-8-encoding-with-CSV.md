# UTF-8 encoding with CSV

If you need to read a text file it will most certainly be in some kind of encoding (utf-8) or another encoding. This can be a very easy task, or it can be the hardest thing in the world! Here's some help when using unicode characters when opening & writing a CSV file using my Geocoder.

## Using UnicodeCSV

First of all [UnicodeCSV](https://github.com/jdunck/python-unicodecsv) is very important in accomplishing this task, read up on it. Also if you want the standard documentation, you can read up DictReader & DictWriter from the standard [CSV Python library](https://docs.python.org/2/library/csv.html).

## Code Example

You can find the following example in the Geocoder's [examples folder](https://github.com/DenisCarriere/geocoder/tree/master/examples).

```python
import geocoder
import unicodecsv
import logging


# CSV Writer
csvfile = open('address_out.csv', 'wb')
fieldnames = ['source', 'address', 'lat', 'lng', 'postal']
writer = unicodecsv.DictWriter(csvfile, fieldnames=fieldnames, encoding='utf-8')
writer.writeheader()

# CSV Reader
with open('address.csv', 'rb') as f:
    reader = unicodecsv.DictReader(f, encoding='iso-8859-1')
    for line in reader:
        address = line['Address']

        # Geocoding
        g = geocoder.google(address)
        if g.ok:
            row = {}
            row['source'] = address
            row['address'] = g.address
            row['lat'] = g.lat
            row['lng'] = g.lng
            row['postal'] = g.postal
            writer.writerow(row)
            logging.info('Geocoding SUCCESS: ' + address)
        else:
            logging.warning('Geocoding ERROR: ' + address)
```