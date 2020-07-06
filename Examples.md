# Examples

## Basics

#### Get a Datastore

```
from core.persistence import Dataset

d = Dataset()
```

#### Load a hdf5 Dataset

```
import h5py

with h5py.File(args.source, 'r') as ds:
  # ...
```