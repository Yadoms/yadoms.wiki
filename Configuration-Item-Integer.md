
# Integer

This type describe an integer data.

![](images/2014-03-26 13_59_15-Yadoms.png)

## Non optionnal fields

### Type descriptor
This field define the type as int

```json
"type" : "int"
```

## Optionnal fields

### Default Value

The defaultValue field permit to set the default value of the parameter it must be set between min and max allowed value if defined.
If not set the default value is 0 rounded by max and min values.

```json
"defaultValue" : "5"
```

### Minimum and Maximum value

It define the min and max values that can be setted in the parameter.

```json
"maximumValue" : "23",
"minimumValue" : "0"
```

![](images/2014-03-26 13_33_30-Yadoms.png)

## Example

```json
"offsetHour" : {
  "type" : "int",
  "name" : "hour offset",
  "description" : "used to make an offset on the time in hour",
  "defaultValue" : "0",
  "maximumValue" : "23",
  "minimumValue" : "0"
}
```