# The Import Script

## v0.2.1

#### Highly variable length string fields
* Converted to indexed strings
#### `version`
* Converted to fixed length strings
#### `country_code`
* Converted to fixed length strings
#### Datetimes
* No empty entries
  * Converted to float64 timestamp objects
  * Additional '_name__day' field as fixed-length string
* Empty entries
  * Additional '_name__set' field as boolean values
#### Dates
* No empty entries
  * Converted_to_float64 timestamp objects
  * Additional '_name__day' field as fixed-length string
* Empty entries
  * Additional '_name__set' field as boolean values
