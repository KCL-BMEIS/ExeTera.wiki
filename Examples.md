# Examples

## Basics

#### Get a Session

```
from hystore.core.session import Session

session = Session()
```

#### Load a hdf5 Dataset and list all of the top level groups

```
import h5py

with h5py.File(args.source, 'r+') as ds:
  for k in ds.keys():
    print(k, ds[k])
```

#### It is often a sensible approach to write derived values to a second datastore. This approach allows you to easily separate your derived results from standard data and saves space as your initial datastore can be used for multiple implementation
```
with h5py.File(args.source, 'r') as src:
  with h5py.File(args.dest, 'w') as dest: # recreate dest from scratch
    ...

with h5py.File(args.source, 'r') as src:
  with h5py.File(args.dest, 'r+') as dest: # recreate dest from scratch
    ...
```


#### Get a field
The field being loaded must represent a valid field (see [Concepts](Concepts))
```
r = session.get(dataset['patient_id'])
print(len(r)) # writes out the length of the field without loading the values
```


#### Load all of the data for a field
```
r = session.get(dataset['patient_id'])
values = r.data[:]
```


#### Create a field
```
patients = dataset['patients']
timestamp = datetime.now(timezone.utc)
isf = session.create_indexed_string(patients, 'foo')
fsf = session.create_fixed_string(patients, 'bar', 10)
csf = session.create_categorical(patients, 'boo', {'no':0, 'maybe':2, 'yes':1})
nsf = session.create_numeric(patients, 'far', 'uint32')
tsf = session.create_timestamp(patients, 'foobar')
```

#### Write to a field in chunks
```
for c in chunks_from_somewhere:
    field.write_part(c)
field.flush()
```

#### Write to a field in a single go
```
field.write(generate_data_from_somewhere())
```

## Medium

#### Thinking in numpy

The most important thing to understand when working with readers is that, once you have read the data from a reader, it is in a numpy ndarray and all of the good practices of working with numpy arrays applies. In particular, performance is massively affected by dropping out of numpy for any reason (iterating loops explicitly, for example).

#### Combining filters
```
foo = session.get(file['foo']).data[:] # a numeric value
bar = session.get(file['bar']).data[:] # a boolean value
result = session.create_numeric(file, 'result', 'bool')
result.write((rfoo == 1) & (rbar == False))
```

## Advanced

#### Use of Session.process

Session.process provides scalability in the case that even a few individual fields are too large to fit in memory. Given a set of readers and writers, it internally iterates over subsets of readers and writers, applying a predicate that you supply to be run on each chunk in turn

```
def multiply_by_2(foo, bar):
    bar[:] = foo * 2

foo = session.get(file['foo'])
bar = session.create_numeric(file, 'bar', 'uint32')

session.process({'foo': foo}, {'bar': bar}, multiply_by_2)
```

#### Sorting

Sorting is done for you by `hystorex process` so that the data is organised as follows:
 * Patients - 'created_at'
 * Assessments - ('patient_id', 'created_at') - this means that all of the assessments for a given patient are grouped together
 * Tests - ('patient_id', 'created_at') - this means that all of the tests for a given patient are grouped together

If you want to change the sorted order it is done as follows:

```
    index = session.dataset_sort_index(session.get(src['foo']), session.get(src['bar']))
    fields_to_sort = ('boo', 'far', 'boofar')
    for f in fields_to_sort:
      session.apply_index(index, session.get(src[f]), session.create_like(src[f], dest, f))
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
