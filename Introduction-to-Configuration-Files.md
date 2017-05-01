# How Configuration Files Work

This discussion will use the crops.yaml attributes file as an example configuration file.

```yaml
inherits: ['db.yaml']

global:
    seperator: ","
    use_schema: True
    name: "attrs"
    filetype: csv

    import_to_db: True
    add_pks: True

    web_paths:
      - url: https://drive.google.com/uc?export=download&id=0B0fngGlnqNt7MDlPWXpEZDlqMEE
        pattern: "*"

    source : "data/attrs/attr_crops.csv"
    output : "data/output/data-africa/crops_attrs/"

    rename:
      "#": "internal_id"
      SPAM_short: "id"
      SPAM_long: "name"
      GROUP: "parent"
tables:
  crop:
    pk: ["id"]
```

## Inheritance
The first line of the [crops.yaml](https://github.com/Datawheel/data-africa-config/blob/master/attrs/crops.yaml) example begins with `inherits: ['db.yaml']`. This will copy over the configuration from the path db.yaml relative to the path where pandasplus is run from. 

## Global settings
The majority of simple configurations will specify their settings in the global scope (more complex files can also specify global settings at the table scope for additionally flexibility). Here is a list explaining the global settings available:

|Setting|Accepted Type|Description|
|---|---|---|
|filetype|String|Allowed formats: excel, csv, json, dta|
|separator|String|For CSV only, which character should be treated as the field delimeter|
|name|String|Name is used to represent the group name to which this file belongs. if `use_schema` is `True`, the name will represent the schema name in the database|
|use_schema|Boolean|When writing tables to the database should the table be stored within a schema? Accepted values are True/False. If this value is false the table will have a name in the format `<global name>_<table name>`|
|import_to_db|Boolean|When a table is finished processing, should the output be written to the database?|
|add_pks|Boolean|When creating a table should a primary key index be added? (If `True`, the primary key will be based on the `pk` value of the table from the configuration)|
|web_paths|URL or a List of dictionaries with keys of `url` and `pattern`|If the file specified in `source` is unavailable attempt to retrieve the data based on the web_path from URL. The first URL with a matching `pattern` will be chosen|
|source|String (file path)|Path to file on disk. If the file does not exist, the program will attempt to find a matching web path and download the content to be saved to the source path|
|output|String (folder path)|Path to an output _folder_ where output results will be stored|
|rename|Dictionary|Key, value pairs specifying column rename instructions in the format `original_name: new_name`|
|tables|Dictionary of Table dictionaries|The tables to create. The key of each table in the `tables` dictionary is used as the table name.

## Table settings
|Setting|Accepted Type|Description|
|---|---|---|
|pk|List of strings|List of columns to define the primary key of a table (required)|
