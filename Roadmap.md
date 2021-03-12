# ExeTera roadmap

ExeTera is under active development. The current roadmap is presented here.

The Roadmap has the following upcoming phases:

1. Key API overhaul
1. Move away from hdf5
1. Performance and scale improvements
1. Cleaner field syntax
1. Integration with Dask

## Key API overhaul

The API needs a number of updates to achieve a stable baseline for dissemination of ExeTera to a wider audience.
This involves the following:
* Deep documentation of the API
* Making the API consistent in signature and accepted types
* Introduction of Dataset and DataFrame objects and moving of functionality from Session to these objects
* Moving of key functionality to Field objects from Session objects

The goals of this work are as follows:
* Abstract the API away from hdf5 specific code so that *Move away from hdf5* can be carried out without changing the API
* Get the API to a point that further changes are either additive (new functionality) or clear improvements, such as *Cleaner field syntax*

## Move away from hdf5

Hdf5 has proven to have a number of undesirable characteristics that can be improved upon with an alternative persisted dataset format:
* hdf5 cannot delete fields from the dataset without explicitly running an external operation that must be run after each ExeTera session
* hdf5 is fragile and must be protected from interrupts that can occur due to a user exiting an operation
* hdf5 is limited in the formats that can be stored

Our goal is to provide a filesystem-based dataset persistence representation that is able to store data as `.npy` / `.npz` files. This will enable us to store data more flexibly, have a more robust schema that means a dataset cannot be rendered unusable by errors, and delete temporary data as soon as we no longer require it, enabling simpler workflows.

## Performance and scale improvements

TODO:

## Cleaner field syntax

TODO:

## Integration with Dask

TODO:
