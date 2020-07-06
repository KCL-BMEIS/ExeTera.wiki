# Examples

## Basics

#### Get a Datastore

```
from core.persistence import Datastore

datastore = Datastore()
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
print(len(r)) # writes out the length of the field without loading the values
```

#### Load all of the data for a field
```
r = datastore.get_reader(dataset['patient_id'])
values = r[:]
```

#### Get a writer for new field
```
patients = dataset['patients']
timestamp = datetime.now(timezone.utc)
isw = datastore.get_indexed_string_writer(patients, 'foo', timestamp)
fsw = datastore.get_fixed_string_writer(patients, 'bar', timestamp, 10)
csw = datastore.get_categorical_writer(patients, 'boo', timestamp, {'no':0, 'maybe':2, 'yes':1})
nsw = datastore.get_numeric_writer(patients, 'far', timestamp, 'uint32')
tsw = datastore.get_timestamp_writer(patients, 'foobar', timestamp)
```
#### Get a compatible writer from a reader
```
reader = datastore.get_reader(group, 'foo')
writer = reader.get_writer(reader, destination_group, 'bar')
```
#### Write to a writer in chunks
```
for c in chunks_from_somewhere:
    writer.write_part(c)
writer.flush()
```

#### Write to a writer in a single go
```
writer.write(generate_data_from_somewhere())
```

## Medium

#### Thinking in numpy

The most important thing to understand when working with readers is that, once you have read the data from a reader, it is in a numpy ndarray and all of the good practices of working with numpy arrays applies. In particular, performance is massively affected by dropping out of numpy for any reason (iterating loops explicitly, for example).

#### Combining filters, the wrong way
```
rfoo = datastore.get_reader(file['foo'])[:] # a numeric value
rbar = datastore.get_reader(file['bar'])[:] # a boolean value
result = datastore.get_writer(file, 'result', timestamp, 'bool')
rresult = result.chunk_factory(len(rfoo))
for i in rfoo:
    rresult[i] = rfoo[i] == 1 and rbar[i] is False
result.write(rresult)
```

#### Combining filters, the right way
```
rfoo = datastore.get_reader(file['foo'])[:] # a numeric value
rbar = datastore.get_reader(file['bar'])[:] # a boolean value
result = datastore.get_writer(file, 'result', timestamp, 'bool')
result.write((rfoo == 1) & (rbar is False))
```

## Advanced

#### Use of DataStore.process

DataStore.process provides scalability in the case that even a few individual fields are too large to fit in memory. Given a set of readers and writers, it internally iterates over subsets of readers and writers, applying a predicate that you supply to be run on each chunk in turn

```
def functor(foo, bar):
    bar[:] = foo * 2

foo = datastore.get_reader(file['foo'])
bar = datastore.get_writer(file, 'bar', ts, 'uint32')

datastore.process({'foo': foo}, {'bar': bar}, functor)
```

#### Joins

Steps for carrying out joins
* Requires primary key and foreign key
  * primary key for this example is patients.id
  * foreign key for this example is assessments.patient_id
* Generate a set of indices for the foreign key (`get_index`)
  * Note, the data must be sorted so that data is sorted primarily on foreign key
* Perform the join given a field in the destination space (required for length), an aggregation function, and the foreign key (`join`)
```
# Example, get assessment count per patient

# create the foreign key
pids = datastore.get_reader(patients['id'])
apids = datastore.get_reader(assessments['patient_id'])
wfkey = datastore.get_writer(assessments, 'fkey', timestamp, 'int64')

datastore.get_index(pids, apids, wfkey)

#join
fkey = datastore.get_reader(assessments['fkey'])
acounts = datastore.get_numeric_writer(patients, 'a_counts', timestamp, 'uint32')

datastore.join(pids, fkey, aggregated_counts, a_counts)
```
