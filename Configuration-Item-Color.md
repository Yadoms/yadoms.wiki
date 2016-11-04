#Color

This type describe a color data

![](TODO)

##Non optionnal fields

###Type descriptor
This field define the type as color

```json
"type" : "color"
```

##Optionnal fields

###Default Value

The defaultValue field permit to set the default value of the parameter.
If not set the default value is a black color "#000000#.

```json
"defaultValue" : "#FF0000"
```

##Example

```json
"plotColor" : {
                 "name" : "Color of the plot",
                 "description" : "Permit to change the color of the plot",
                 "type" : "color",
                 "defaultValue" : "#0000FF"
              }
```
