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

|Setting|Description|
|---|---|
|filetype|Allowed formats: excel, csv, json, dta|
|separator|For CSV only, which character should be treated as the field delimeter|
|name|Name is used to represent the group name to which this file belongs. if `use_schema` is `True`, the name will represent the schema name in the database|
|use_schema|When writing tables to the database should the table be stored within a schema? Accepted values are True/False. If this value is false the table will have a name in the format `<global name>_<table name>`|