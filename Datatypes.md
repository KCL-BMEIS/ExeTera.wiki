# Datatypes

In order to maximise performance, both in terms of processing speed and memory footprint, ExeTera goes to a great deal of effort to use data representations that are as efficient as possible. All of the data in a CSV file is represented as strings, and must be converted to the appropriate datatypes in order to be processed quickly once in an ExeTera datastore.

## ExeTera Datatypes

ExeTera makes the following datatypes available for use:
* Variable length (indexed) strings as `IndexedStringField` objects
* Fixed-length strings as `FixedStringField` objects
* Numerical values as `NumericField` objects
* Categorical values as `CategoricalField` objects
* DateTime / Date values `TimestampField` objects

### `IndexedStringField`s

### `FixedStringField`s

### `NumericalField`s

### `CategoricalField`s

### `TImestampField`s
