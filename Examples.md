# Examples

## Basics

#### Get a Datastore

```
from core.persistence import Dataset

d = Dataset()
```

#### Load a hdf5 Dataset and list all of the top level groups

```
import h5py

with h5py.File(args.source, 'r+') as ds:
  for k in ds.keys():
    print(k, ds[k])
```

#### Get a reader from a field
The field being loaded must represent a valid field (see [Concepts](Concepts))
```
r = datastore.get_reader(dataset['patient_id'])
```

#### Load all of the data for a field
```
r = datastore.get_reader(dataset['patient_id'])
values = r[:]
```

