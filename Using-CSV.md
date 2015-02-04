#Writting to CSV

```
import geocoder
import csv

g = geocoder.arcgis('Avenida da Republica, Lisboa')

with open('test.csv', 'wb') as f:
    writer = csv.DictWriter(f, fieldnames=g.fieldnames)
    writer.writeheader()
    writer.writerow(g.json)
```