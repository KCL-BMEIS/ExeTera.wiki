# Intermediate Examples (0.5 onwards)

## Thinking in numpy

ExeTera provides a rich and growing set of operations that can be carried out directly on Fields rather than having to fetch the underlying data. There are still some times that you may need to fetch the underlying data directly. If you need to do so, it is important to understand that the underlying arrays returned by `data` are numpy arrays (excepting for indexed string fields which returns a list of strings).
The most important thing to understand when working with the underlying data is that it is in a numpy ndarray and all of the good practices of working with numpy arrays applies. In particular, performance is massively affected by dropping out of numpy for any reason (iterating loops explicitly, for example).

## Combining filters - not recommended
```
df # a dataframe containing the fields of interest

foo = df['foo']
bar = df['bar']


# terrible way - very slow as we are are reading each element from storage in turn

result = np.zeros(len(foo), dtype=bool)
for i in len(foo):
  result = foo.data[i] == 1 and bar.data[i] is False
df.create_numeric('result', 'bool').data.write(result)


# better but still slow as explicit iteration in numpy is discouraged

result = np.zeros(len(foo), dtype=bool)
foo_ = foo.data[:]
bar_ = bar.data[:]
for i in len(foo):
  result[i] = foo[r] == 1 and bar[r] is False
df.create_numeric('result', 'bool').data.write(result)
```

## Combining filters - recommended
```
# we can make use of fields directly rather than fetching the underlying numpy arrays
# we recommend this approach in general

df # a dataframe containing the fields of interest

foo = df['foo']
bar = df['bar']
df['result'] = (foo == 1) & (bar == False)

# or just

df['result'] = (df['foo'] == 1) & (df['bar'] == False)


# fetching numpy arrays

foo_ = df['foo'].data[:]
bar_ = df['bar'].data[:]
df.create_numeric('result', 'bool').data.write((foo_ == 1) & (bar_ == False))
```

There are still circumstances in which it may be better to fetch the underlying numpy arrays.
One such example is if you are checking the same value multiple times:

```
df # a dataframe containing the fields of interest

# one read of foo from storage

foo_ = df['foo'].data[:]
result = np.where(np.logical_or(foo_ == 4, foo_ == 3), True, False)
df.create_numeric('result', 'bool').data.write(result)


# two reads of foo from storage

df['result'] = (df['foo'] == 4) | (df['foo'] == 3)
```

# Filtering

Filtering is performed through the use of the `apply_filter` function. This can be performed on
individual fields or at a dataframe level. `apply_filter` applies the filter on data rows.

## Filter a dataframe
Note, this operation is destructive. It will overwrite the contents of the existing dataframe in storage.
```
df = # get a dataframe from somewhere

# apply a filter to the dataframe

filt = df['foo'] > 4
df.apply_filter(filt)

```

## Filter a dataframe, preserving the source dataframe

This operation creates a new dataframe and writes the filtered fields to it.

```
ds = # get a dataset from somewhere
df_foo = ds['foo']
df_bar = ds.create_dataframe('bar')
df_foo.apply_filter(df_foo['foobar'] > 4, df_bar)
```


# Sorting

Putting your data into the most appropriate order is very important for scaling of complex operations.
Certain operations in ExeTera require that the data is presented in sorted order in order to be able
to run correctly:
 * ordered_merges
 * generation and application of spans

Changing sorted order can be done in one of two ways:
 1. Session.sort_on
 2. session.dataset_sort_index followed by session.apply_index

Either way, you must specify how you want the fields to be sorted. This is done through selecting the fields
to be sorted on. You can select one or more fields and the fields will be applied in order

## Sorting with `sort_on`

Session.sort_on is provided for when you want to sort all of the fields in a group. You can sort in-place
or you can sort and add the resulted sorted fields to a destination group

### Sorting in place

```
    # sort in place
    session.sort_on(source_group, source_group, ('id',), write_mode='overwrite')
```

### Sorting to another group

```
    # source to a destination group
    session.sort_on(source_group, dest_group, ('foreign_key', 'created_at'))
```

## Sorting with `dataset_sort_index`

When sorting with `dataset_sort_index` we first get the permutation of the current indices to the sorted order.
We can then apply this to each of the fields that we want to reorder, as follows

```
    index = session.dataset_sort_index(session.get(src['foo']), session.get(src['bar']))
    fields_to_sort = ('boo', 'far', 'boofar')
    for f in fields_to_sort:
      session.apply_index(index, session.get(src[f]), session.create_like(src[f], dest, f))

    # alternatively, you can apply the index destructively to a field
    for f in fields_to_sort:
      session.apply_index(index, src[f], src[f]) 
```

# Joining / merging

ExeTera has `merge_left`, `merge_right` and `merge_inner` functions that provide pandas-like merge functionality.

```
id = session.get(patients['id'])
patient_id = session.get(assessments['patient_id']
age = session.get(patient['age'])
height = session.get(patient['height'])
assessment_age = session.create_like(patients['age'], assessments, 'age') 
assessment_height = session.create_like(patients['height'], assessments, 'height')
s.merge_left(patient_id, id, right_fields=(age, height), right_writers=(assessment_age, assessment_height))
```

## Joining / merging - old way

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
