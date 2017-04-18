# Enumeration

This type describe a value taken from a list

[[images/2014-03-26 14_15_39-Yadoms.png]]

## Non optionnal fields

### Type descriptor
This field define the type as enumeration

```json
"type" : "enum"
```

### List of values
This field define the list of values that can be set to the parameter

```json
"values" : {
             "12H" : "12 hours",
             "24H" : "24 hours"
          }
```

## Optionnal fields

### Sort
Allow to sort alphabetically the enumeration (sort on the values).
If not defined, the enumeration combobox is sorted by key

```json
"sort" : "true"
```

### Default Value

The defaultValue field permit to set the default value of the parameter.
If not set the default value is the first items in the values list

```json
"defaultValue" : "12H"
```

## Example

```json
"timeFormat" : {
      "name" : "time format",
      "description" : "Permit to change the time format of the clock",
      "type" : "enum",
      "values" : {
         "12H" : "12 hours",
         "24H" : "24 hours"
      },
      "defaultValue" : "12H"
   }
```
