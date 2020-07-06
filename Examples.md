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