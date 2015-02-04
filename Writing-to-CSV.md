#Writing to CSV

## Single Address

```python
import geocoder
import csv

g = geocoder.arcgis('Avenida da Republica, Lisboa')

with open('test.csv', 'wb') as f:
    writer = csv.DictWriter(f, fieldnames=g.fieldnames)
    writer.writeheader()
    writer.writerow(g.json)
```
**Note**: The `fieldnames` is new in 1.1.3, `attributes` in the earlier versions.

## Multiple Address

```python
import geocoder
import csv

with open('test.csv', 'wb') as f:
    writer = csv.DictWriter(f, fieldnames=g.fieldnames)
    writer.writeheader()

    for location in ['Canada', 'Portugual', 'Spain']:
        g = geocoder.google(location)
        writer.writerow(g.json)
```