
# Boolean

This type describe a boolean data

[[images/2014-03-26 13_37_51-Yadoms.png]]

## Non optionnal fields

### Type descriptor
This field define the type as string

```json
"type" : "bool"
```

## Optionnal fields

### Default Value

The defaultValue field permit to set the default value of the parameter.
If not set the default value is false.

```json
"defaultValue" : "true"
```

## Example

```json
"enabled" : {
  "type" : "bool",
  "name" : "enabled",
  "description" : "Permit to enable the widget",
  "defaultValue" : "true"
}
```
