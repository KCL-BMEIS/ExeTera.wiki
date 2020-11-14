Refactoring ExeTera

A number of high-level, big impact changes need to be made to the ExeTera codebase. These are required to make ExeTera API more generalisable and easier to use, but allow to allow for upcoming changes to be carried out with less impact, both in terms of code changes and in terms of changes to the API.

The following major refactors are planned:
 * Remove all covid-specific code from ExeTera into ExeTeraCovid
 * Move all data access inside the `Session` object
 * Move ExeTera away from HDF5 as a storage mechanism
   * Provide file-system-based datastore
   * Provide server-based datastore
