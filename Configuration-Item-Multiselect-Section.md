# MultiSelect sections

This type allows user to create a list of optional items.
Each item can be enable/disable.


## Non optionnal fields

### Type descriptor
This field define the type as a multiSelect section

```json
"type" : "multiSelectSection"
```

### Content

The content section contains an item.

```json
"Protocols": {
  "type": "multiSelectSection",
  "content": {
    "AE Blyss": {
      "type": "bool"
    }
  }
}
```


## Ooptionnal fields

The enable/disable state of each item can be provided by the `defautValue` tag (default to false if not provided).

```json
"defautValue" : true
```

## Example

```json
"Protocols": {
  "type": "multiSelectSection",
  "content": {
    "AE Blyss": {
      "type": "bool",
      "defaultValue": true
    }
  }
}
```
