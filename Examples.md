# Examples

## Basics

These examples are focussed on getting you started with simple operations such as opening one or more datasets through the `Session` object, reading and writing fields, and how to manage your datasets when working with `ExeTera`

---

### Sessions

#### Creating a session object
Creating a `Session` object can be done multiple ways, but we recommend that you wrap the session in a [context manager (`with` statement)](https://docs.python.org/3/reference/compound_stmts.html#the-with-statement). This allows the Session object to automatically manage the datasets that you have opened, closing them all once the `with` statement is exited.
Opening and closing datasets is very fast. When working in jupyter notebooks or jupyter lab, please feel free to create a new `Session` object for each cell.

```
from hystore.core.session import Session

# recommended
with Session() as s:
  ...

# not recommended
s = Session()
```

---

### Loading dataset(s)

Once you have a session, the next step is typically to open a dataset.
Datasets can be opened in one of three modes:
 * read - the dataset can be read from but not written to
 * append - the dataset can be read from and written to
 * write - a new dataset is created (and will overwrite an existing dataset with the same name)

```
with Session() as s:
  ds1 = s.open_dataset('/path/to/my/first/dataset/a_dataset.hdf5', 'r', 'ds1')
  ds2 = s.open_dataset('/path/to/my/second/dataset/another_dataset.hdf5', 'r+', 'ds2')
```

---

### Closing a dataset

Closing a dataset is done through Session.close_dataset, as follows

```
with Session() as s:
  ds1 = s.open_dataset('/path/to/dataset.hdf5', 'r', 'ds1')

  # do some work
  ...

  s.close_dataset('ds1')
```

---

### Enumerating the 'tables' present in a dataset

A typical ExeTera datastore is partitioned into logical tables representing a collection of closely related fields. This can be viewed as being very similar to a SQL data table or a pandas DataFrame.
```
with Session() as s:
  ds = s.open_datset('/path/to/dataset.hdf5', 'r', 'ds')

  # list the tables present in this dataset
  for k in ds.keys():
    print(k)

```

---

#### Get a field
The field being loaded must represent a valid field (see [Concepts](Concepts))
```
r = session.get(dataset['patient_id'])
print(len(r)) # writes out the length of the field without loading the values
```

---

#### Load all of the data for a field
```
r = session.get(dataset['patient_id'])
values = r.data[:]
```

---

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

#### Referring to fields
Most of the session functions accept various representations of fields. The ones that are a bit more restrictive will be made more flexible in future releases. The following calls to apply_index are equivalent.

```
index = index_from_somewhere()
raw_foo = a_numpy_array_from_somewhere()
result = session.apply_index(index, src['foo']) # refer to the hdf5 Group that represents the field
result = session.apply_index(index, session.get(src['foo']) # refer to the field
result = session.apply_index(index, session.get(src['foo'].data[:]) # refer to the data in the field
result = session.apply_index(index, raw_foo) # refer to a numpy array
```

## Medium

#### Thinking in numpy

The most important thing to understand when working with readers is that, once you have read the data from a reader, it is in a numpy ndarray and all of the good practices of working with numpy arrays applies. In particular, performance is massively affected by dropping out of numpy for any reason (iterating loops explicitly, for example).

#### Combining filters - awkward way
```
foo = session.get(file['foo']).data[:] # a numeric value
bar = session.get(file['bar']).data[:] # a boolean value
result = session.create_numeric(file, 'result', 'bool')

# terrible way - very slow
for i in len(foo):
  result.write_part(foo[i] == 1 and bar[i] is False)
result.complete()

# better but still slow
result_= np.zeros(len(foo), dtype=np.bool)
for r in len(result):
  result_[r] = foo[r] == 1 and bar[r] is False
result.write(result_)
```

#### Combining filters - numpy way
```
foo = session.get(file['foo']).data[:] # a numeric value
bar = session.get(file['bar']).data[:] # a boolean value
result = session.create_numeric(file, 'result', 'bool')
result.write((rfoo == 1) & (rbar == False))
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

    # alternatively, you can apply the index destructively to a field
    for f in fields_to_sort:
      session.apply_index(index, src[f], src[f]) 
```

#### Joining / merging - recommended way

HyStore has `merge_left`, `merge_right` and `merge_inner` functions that provide pandas-like merge functionality.

```
id = session.get(patients['id'])
patient_id = session.get(assessments['patient_id']
age = session.get(patient['age'])
height = session.get(patient['height'])
assessment_age = session.create_like(patients['age'], assessments, 'age') 
assessment_height = session.create_like(patients['height'], assessments, 'height')
s.merge_left(patient_id, id, right_fields=(age, height), right_writers=(assessment_age, assessment_height))
```

#### Joining / merging - old way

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
pids = session.get(patients['id'])
apids = session.get(assessments['patient_id'])
wfkey = datastore.create_numeric(assessments, 'fkey', 'int64')

session.get_index(pids, apids, wfkey)

# join
fkey = session.get(assessments['fkey'])
a_counts = session.create_numeric(patients, 'a_counts', 'uint32')

session.join(pids, fkey, aggregated_counts, a_counts)
```
### Advanced

#### Use of Session.process

Session.process provides scalability in the case that even a few individual fields are too large to fit in memory. Given a set of readers and writers, it internally iterates over subsets of readers and writers, applying a predicate that you supply to be run on each chunk in turn

```
def multiply_by_2(foo, bar):
    bar[:] = foo * 2

foo = session.get(file['foo'])
bar = session.create_numeric(file, 'bar', 'uint32')

session.process({'foo': foo}, {'bar': bar}, multiply_by_2)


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



