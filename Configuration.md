#Configuration

Plugins and widget can be configured. To prevent developper to manage himself the configuration, a standard configuration process has been defined.
You just have to define the configuration schema in the package.json file

![](images/2014-03-26 13_39_11-Yadoms.png)

In order to manage configuration, the developer must provide a configuration schema in the description of its package.json file.
This schema describe all parameters which can be configured in the configuration form.

Somme kind of types of parameter are available for plugins and widget and some others are only for plugins or widgets.

####Translated fields

There are two fields that are in every type of parameter and have to be translated. 

The name and the description.
The name is used to define the visible name of the parameter.
The description is used to define the description of the parameter to help the user to set value. 

![](images/2014-03-26 13_38_11-Yadoms.png)

They must be directly in the parameter description in the package.json like this example 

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

In this case the translated fields must be found in all language files except en.json in the following format. This example can be found in the fr.json file

The description field supports [mardown](https://en.wikipedia.org/wiki/Markdown).

```json
{
   "configurationSchema" : {
      "offsetHour" : {
         "name" : "Offset d'heure",
         "description" : "Permet de faire un offset sur l'heure courante"
      }
      ...
   }
}
```

##Common Types

###int

This type describe an integer data.

![](images/2014-03-26 13_59_15-Yadoms.png)

####Non optionnal fields

#####Type descriptor
This field define the type as int

```json
"type" : "int"
```

####Optionnal fields

#####Default Value

The defaultValue field permit to set the default value of the parameter it must be set between min and max allowed value if defined.
If not set the default value is 0 rounded by max and min values.

```json
"defaultValue" : "5"
```

#####Minimum and Maximum value

It define the min and max values that can be setted in the parameter.

```json
"maximumValue" : "23",
"minimumValue" : "0"
```

![](images/2014-03-26 13_33_30-Yadoms.png)

####Example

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

###decimal

This type describe a decimal data like 5.3. Decimal separator can be a "." or a ",".

![](images/2014-03-26 13_34_43-Yadoms.png)

####Non optionnal fields

#####Type descriptor
This field define the type as decimal

```json
"type" : "decimal"
```

####Optionnal fields

#####Default Value

The defaultValue field permit to set the default value of the parameter it must be set between min and max allowed value if defined.
If not set the default value is 0.0 rounded by max and min values.

```json
"defaultValue" : "5.2"
```

#####Minimum and Maximum value

It define the min and max values that can be setted in the parameter.

```json
"maximumValue" : "17.8",
"minimumValue" : "0"
```

#####Precision

It define the precision of the decimal number. The value correspond to the number of digits after the decimal separator.

```json
"precision" : "2"
```

####Example

```json
"CurrentCoefficient" : {
  "type" : "decimal",
  "name" : "correction coefficient",
  "description" : "Set a correction coefficient to adjust the value",
  "defaultValue" : "0.0",
  "maximumValue" : "1.0",
  "minimumValue" : "-1.0",
  "precision" : "2"
}
```

###enumeration

This type describe a value taken from a list

![](images/2014-03-26 14_15_39-Yadoms.png)

####Non optionnal fields

#####Type descriptor
This field define the type as enumeration

```json
"type" : "enum"
```

#####List of values
This field define the list of values that can be set to the parameter

```json
"values" : {
             "12H" : "12 hours",
             "24H" : "24 hours"
          }
```

####Optionnal fields

#####Sort
Allow to sort alphabetically the enumeration (sort on the values).
If not defined, the enumeration combobox is sorted by key

```json
"sort" : "true"
```

#####Default Value

The defaultValue field permit to set the default value of the parameter.
If not set the default value is the first items in the values list

```json
"defaultValue" : "12H"
```

####Example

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

###string

This type describe a string data

![](images/2014-03-26 13_37_34-Yadoms.png)

####Non optionnal fields

#####Type descriptor
This field define the type as string

```json
"type" : "string"
```

####Optionnal fields

#####Default Value

The defaultValue field permit to set the default value of the parameter.
If not set the default value is an empty string.

```json
"defaultValue" : "john"
```

#####Maximum length

It define the max size of the string.

```json
"maximumLength" : "30"
```

#####Required field

It defined the field as required. It is not possible to validate the form without have been filling at least one character in this field.

```json
"required" : "true"
```

#####Encrypted field

It defined the field as encrypted. It will be shown as a password in the configuration form. The text will be encrypted with a light encrypting algorithm before sending it to the server. There is two kind of password based on usages. You can define decrytable passwords or not.
Encryption method will be chosen depending on the "decryptable" attribute value. 
A plugin or a widget can ask for parameters and could decrypt password if "decrytable" attribue is set. If it is not decryptable, the plugin or widget could only encrypt his string using MD5 hex encoding and compare it the the encoded string.

If omitted, the password is decryptable.

```json
"encrypted" : "true",
"decryptable" : "true"
```

#####Regular expression

It is possible to set a regex in order to make validation of the field. The regex must be with an error message which can be translated as same as name and description fields.

```json
"regex" : "([0-9]{1,3}\\.){3}[0-9]{1,3}",
"regexErrorMessage" : "Must be an ipv4 adress like 192.168.0.12"
```

####Example

```json
"ipAddress" : {
    "type" : "string",
    "name" : "IP Address",
    "description" : "Set the IP Address of the peripheral",
    "regex" : "([0-9]{1,3}\\.){3}[0-9]{1,3}",
    "regexErrorMessage" : "Must be an ipv4 adress like 192.168.0.12",
    "required" : "true"
}
```

###boolean

This type describe a boolean data

![](images/2014-03-26 13_37_51-Yadoms.png)

####Non optionnal fields

#####Type descriptor
This field define the type as string

```json
"type" : "bool"
```

####Optionnal fields

#####Default Value

The defaultValue field permit to set the default value of the parameter.
If not set the default value is false.

```json
"defaultValue" : "true"
```

####Example

```json
"enabled" : {
  "type" : "bool",
  "name" : "enabled",
  "description" : "Permit to enable the widget",
  "defaultValue" : "true"
}
```

###device

This type allow developper to ask for a keyword of a device selection. He can ask for a list of device that match a capacity (ie: device that get temperature) or the list of device that have a keyword type in particular.

[[img alt="TODO"]]

####Non optionnal fields

#####Type descriptor
This field define the type as device

```json
"type" : "device"
```

#####Expected keyword access
This field define the kind of access to the keyword that the device must have at least once. The value can be "get", "set" or "getSet".

```json
"expectedKeywordAccess" : "get"
```

#####Expected type
This field define the type of keyword that the device must have at least once. The type can be "numeric", "string", "bool", "nodata" or "json". If this field is not present. It's must have expectedCapacity property. It can be a list.

```json
"expectedKeywordType" : "numeric"
```

```json
"expectedKeywordType" : ["numeric", "bool"]
```

#####Expected capacity
This field define the capacity that the device must have at least once. If this field is not present. It's must have expectedKeywordAccess property. It can be a list.

```json
"expectedCapacity" : "switch"
```

```json
"expectedCapacity" : ["switch", "dimmable"]
```

####Example

```json
"device" : {
         "name" : "Temp Sensor",
         "description" : "Device which provide switch",
         "type" : "device",
         "expectedCapacity" : ["switch", "dimmable"],
         "expectedKeywordAccess" : "get"
      }
```

```json
"device" : {
         "name" : "Data to chart",
         "description" : "Data of a device that will be charted",
         "type" : "device",
         "expectedKeywordType" : "numeric",
         "expectedKeywordAccess" : "get"
      }
```

###color

This type describe a color data

![](TODO)

####Non optionnal fields

#####Type descriptor
This field define the type as color

```json
"type" : "color"
```

####Optionnal fields

#####Default Value

The defaultValue field permit to set the default value of the parameter.
If not set the default value is a black color "#000000#.

```json
"defaultValue" : "#FF0000"
```

####Example

```json
"plotColor" : {
                 "name" : "Color of the plot",
                 "description" : "Permit to change the color of the plot",
                 "type" : "color",
                 "defaultValue" : "#0000FF"
              }
```

###section

This type allow user to make sections. They are used to group configuration items.

![](images/2014-03-26 13_37_56-Yadoms.png)

####Non optionnal fields

#####Type descriptor
This field define the type as a section

```json
"type" : "section"
```

#####Content

The content section contains all configuration fields that have to be in the section.

```json
"content" : {
            "booleanParameter" : {
               "type" : "bool",
               "name" : "enabled",
               "description" : "Permit to enable the widget",
               "defaultValue" : "true"
            }
```

####Optionnal fields

#####Checkbox to enable / disable the section

This parameter permit to add a checkbox at the top of the section that enable or disable the section.
It can be used for example to have an advanced configuration section for expermiented users only.
When the section is disabled, it collapse all the content of the section.
If not set the default value is false.

```json
"enableWithCheckBox" : "true"
```

#####Default value for enable / disable checkbox

This parameter permit set the default value of the checkbox that permit you to enable or disable the section.
If not set the default value is false.

```json
"enableWithCheckBoxDefaultValue" : "false"
```

####Example

```json
"advancedParameters" : {
          "type" : "section",
          "name" : "Advanced parameters",
          "description" : "For advanced users only",
          "enableWithCheckBox" : "true",
          "enableWithCheckBoxDefaultValue" : "false",
          "content" : {
             "booleanParameter" : {
                "type" : "bool",
                "name" : "enabled",
                "description" : "Permit to enable the widget",
                "defaultValue" : "true"
             },
             "CurrentCoefficient" : {
                "type" : "decimal",
                "name" : "correction coefficient",
                "description" : "Set a correction coefficient to adjust the value",
                "defaultValue" : "0.0",
                "maximumValue" : "1.0",
                "minimumValue" : "-1.0",
                "precision" : "2"
             }
          }
       }
```

###Selectable sections

This type allow user to have many sections with a radiobutton which can active only once at a time.
It can be used for example if you have many mean of connection to your device. The user can choose the section which corresponding to its and all configuration items are automatically shown.


![]("todo")

####Non optionnal fields

#####Type descriptor
This field define the type as a radio section

```json
"type" : "radioSection"
```

#####Content

The content section contains all sections that can be selected with all their content.
Be careful ! The first level elements must be sections. If you have string or decimal parameter to ask, use a section to put all your item inside.

```json
"content" : {
             "ethernet" : {
                "type" : "section",
                "name" : "Ethernet",
                "description" : "An ethernet connection",
                "content" : {
                   "ipAddress" : {
                      "type" : "string",
                      "name" : "IP Address",
                      "description" : "Set the IP Address of the peripheral"
                   }
                }
             },
             "serial" : {
                "type" : "section",
                "name" : "Serial",
                "description" : "A serial Connection",
                "content" : {
                   "serialPort" : {
                      "type" : "string",
                      "name" : "Serial Port Name",
                      "description" : "Set the serial port name where the peripheral is plugged on of the peripheral"
                   }
                }
             }
          }
```

####Example

```json
"connection" : {
          "type" : "radioSection",
          "name" : "Connection",
          "description" : "kind of connection used",
          "content" : {
             "ethernet" : {
                "type" : "section",
                "name" : "Ethernet",
                "description" : "An ethernet connection",
                "content" : {
                   "ipAddress" : {
                      "type" : "string",
                      "name" : "IP Address",
                      "description" : "Set the IP Address of the peripheral"
                   }
                }
             },
             "serial" : {
                "type" : "section",
                "name" : "Serial",
                "description" : "A serial Connection",
                "content" : {
                   "serialPort" : {
                      "type" : "string",
                      "name" : "Serial Port Name",
                      "description" : "Set the serial port name where the peripheral is plugged on of the peripheral"
                   }
                }
             }
          }
       }
```

##Binding

Some configuration items or values are dynamic and depends on the instance of a plugin. So there is a mechanism that allow you to fill some fields of configurationSchema dynamically.
You can bind functions of your plugin or system functions that provide dynamic content. this content is added to the configuration schema before applying it.

For more information about binding see: [[json-binding]]


##Full configuration example

This example illustrate a configuration which use most of configuration items

```json
"configurationSchema": {
       "intParameter" : {
          "type" : "int",
          "name" : "int parameter",
          "description" : "test of an int parameter",
          "defaultValue" : "0",
          "maximumValue" : "23"
       },
       "coefficient" : {
          "type" : "decimal",
          "name" : "coeff parameter",
          "description" : "test of an decimal parameter",
          "defaultValue" : "1.23",
          "maximumValue" : "2",
          "minimumValue" : "-2",
          "precision" : "2"
       },
       "timeFormat" : {
          "name" : "time format",
          "description" : "Permit to change the time format of the clock",
          "type" : "enum",
          "values" : {
             "12H" : "12 hours",
             "24H" : "24 hours"
          },
          "defaultValue" : "12H"
       },
       "prefixText" : {
          "name" : "String parameter",
          "description" : "A free text parameter",
          "type" : "string",
          "defaultValue" : "default value",
          "maximumLength" : "30"
       },
       "booleanParameter" : {
          "name" : "Enabled",
          "description" : "Permit to enable the widget",
          "type" : "bool",
          "defaultValue" : "true"
       },
       "advancedParameters" : {
          "type" : "section",
          "name" : "Advanced parameters",
          "description" : "For advanced users only",
          "enableWithCheckBox" : "true",
          "enableWithCheckBoxDefaultValue" : "false",
          "content" : {
             "booleanParameter" : {
                "type" : "bool",
                "name" : "enabled",
                "description" : "Permit to enable the widget",
                "defaultValue" : "true"
             },
             "CurrentCoefficient" : {
                "type" : "decimal",
                "name" : "correction coefficient",
                "description" : "Set a correction coefficient to adjust the value",
                "defaultValue" : "0.0",
                "maximumValue" : "1.0",
                "minimumValue" : "-1.0",
                "precision" : "2"
             }
          }
       }
    }
```