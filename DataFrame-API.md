# DataFrames

The ExeTera `DataFrame` object is intended to be familiar to users of Pandas, albeit not identical.

## Differences
ExeTera works with [`Dataset`](https://github.com/KCL-BMEIS/ExeTera/wiki/Dataset-API)s, which are backed up by physical key-value HDF5 datastores on drives, and, as such, there are necessarily some differences between the Pandas `DataFrame`:
 * Pandas DataFrames enforce that all Series ([`Field`](https://github.com/KCL-BMEIS/ExeTera/wiki/Field-API)s in ExeTera terms) are the same length. ExeTera doesn't require this, but there are then operations that do not make sense unless all fields are of the same length. ExeTera allows DataFrames to have fields of different lengths because the operation to apply filters and so for to a DataFrame would run out of memory on large DataFrames

## DataFrame usage examples

### Create a new Field

```

