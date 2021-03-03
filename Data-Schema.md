# Data schema definition

As CSV files don't provide a first-class way of carrying type information, this must somehow be determined so that it can be stored and processed efficiently. There are several approaches that typically get used to achieve this.
* Discovering the schema from the dataset
* Specifying the schema

## Discovering the schema from the dataset

This method involves parsing the data to understand what data types may be present. Typically, it involves falling back to the most specialised format that fits the data. This is complicated by a couple of factors though. The first complication is that a csv file may have fields that contain a mixture of empty entries and typed values. In this case, we may want to convert this single field into two fields, one that is strongly typed for the values that are present, and one indicating whether values are present. The second complication is that very large files impose a significant upfront cost during schema discovery, and we wish to avoid that if possible. The third complication is that some string fields contain only a few categorical values, and we need to identify when this is the case and convert the field to integer values with an accompanying key. What we cannot do however, is recover any implicit ordering to the categories.

## Specifying the schema

A manual specification of the schema may be more time-consuming, but it allows full control over the resulting fields. A hybrid approach is of course possible, where schema discovery is performed and then manually corrected, but this is not implemented for ExeTera at present.

# The Schema

The ExeTera schema is a json file containing a description of each group and the fields that make up the groups.

## Top level tags
ExeTera expects two top-level tags. The first indicates that this is an ExeTera schema file, and the second is a `schema` tag.

```
{
    "exetera": {
        "version": "1.0.0"
    },
    "schema": {
        ...
    }
}
```

Note that older versions of the schema can have `hystore` (the old name for exetera) instead of `exetera`.

## Schema tag

The schema tag contains a set of group tags that indicate the name of each group

```
{
    ...
    "schema": {
        <table1>: ...,
        <table2>: ...,
        <table_blah>: ...
    }
}
```

Each entry contains a dictionary conforming to the table schema element.

### Table tag

Each table entry describes a single table, the relationships between them, and descriptions for the fields within them.

```
<a_table>: {
  "primary_keys": ...,
  "foreign_keys": ...,
  "fields": ...
}
```

#### Table: primary key tag

Primary keys is a list of fields in the table that together uniquely identify each row:
 * This tag can be absent if the table has no primary key.
 * If there is a single primary key, the tag contains a single string corresponding to the name of the field
 * If the key is a compound key, the tag contains an array which itself contains a list of strings

```
"primary_keys": <foo>

"primary_keys": [<foo>, <bar>]
```


#### Table: foreign keys tag

Foreign keys is a list of fields in the table that act as foreign keys into other tables.
Each foreign key can be a foreign key into multiple tables. If it is a foreign key into a single table, then the array surrounding each entry can be omitted

```
<a_foreign_key>: {
    <a_table>: {
        "key": <a_key>
    },
    <another_table>: {
        "key": <another_key>
    }
}
```

### Schema: fields

```
<table_name>: {
    "primary_keys": [<field1>, <field2>],
    "foreign_keys": {
        <field3>: {
            <other_table>: {
                "key": <other_table_field_1>
            }
        }
    },
    <fields>: {
        <field1>: ...,
        <field2>: ...,
        <field3>: ...,
        ...
    }
}
```

