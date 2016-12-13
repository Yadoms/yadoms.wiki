#Keyword

This type allow developper to ask for a keyword of a device selection. He can ask for a list of device that match a capacity (ie: device that get temperature) or the list of device that have a keyword type in particular.

[[img alt="TODO"]]

##Non optionnal fields

###Type descriptor
This field define the type as keyword

```json
"type" : "keyword"
```

###Expected keyword access
This field define the kind of access to the keyword that the device must have at least once. The value can be "get", "set" or "getSet".

```json
"expectedKeywordAccess" : "get"
```

###Expected type
This field define the type of keyword that the device must have at least once. The type can be "numeric", "string", "bool", "nodata" or "json". If this field is not present. It's must have expectedCapacity property. It can be a list.

```json
"expectedKeywordType" : "numeric"
```

```json
"expectedKeywordType" : ["numeric", "bool"]
```

###Expected capacity
This field define the capacity that the device must have at least once. If this field is not present. It's must have expectedKeywordAccess property. It can be a list.

```json
"expectedCapacity" : "switch"
```

```json
"expectedCapacity" : ["switch", "dimmable"]
```

##Example

```json
"keyword" : {
         "name" : "Temp Sensor",
         "description" : "Device which provide switch",
         "type" : "keyword",
         "expectedCapacity" : ["switch", "dimmable"],
         "expectedKeywordAccess" : "get"
      }
```

```json
"keyword" : {
         "name" : "Data to chart",
         "description" : "Data of a device that will be charted",
         "type" : "keyword",
         "expectedKeywordType" : "numeric",
         "expectedKeywordAccess" : "get"
      }
```
