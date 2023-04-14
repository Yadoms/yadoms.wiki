# Time

This type describe a time data

## Non optionnal fields

### Type descriptor
This field define the type as time

```json
"type" : "time"
```

## Optionnal fields

### Default Value

The defaultValue field permit to set the default value of the parameter.
If not set the default value is "00:00".

```json
"defaultValue" : "12:30"
```


## Example

```json
"AutotestStartTime" : {
    "type" : "time",
    "required" : "true",
    "defaultValue": "12:30"
}
```
