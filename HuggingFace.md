This dataset is exposed and available via the Hugging Face datasets
framework.

```python
from datasets import load_dataset
dataset = load_dataset('wadhwani-ai/pest-management-opendata', streaming=True)
```

Because of the datasets size, it is recommended that the streaming
interface be used (`streaming=True`), however that is optional.

## Usage

Bounding boxes are stored as geospatial types. Once loaded, they can be
read as follows:

```python
from shapely.wkb import loads

for (s, data) in dataset.items():
    for d in data:
        pests = d['pests']
        iterable = map(pests.get, ('label', 'geometry'))
        for (i, j) in zip(*iterable):
            geom = loads(j)
            print(i, geom.bounds)
```

The bounds of a geometry are what most object detection systems
require. See the [Shapely
documentation](https://shapely.readthedocs.io/en/stable/manual.html#object.bounds)
for more.
