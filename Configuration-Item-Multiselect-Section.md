# Multiselect sections

This type allows user to create a list of optional items.
Each item can be enable/disable.


## Non optionnal fields

### Type descriptor
This field define the type as a multiselect section

```json
"type" : "multiselectSection"
```

### Content

The content section contains an item.

```json
"Protocols": {
  "type": "multiselectSection",
  "content": {
    "AE Blyss": { }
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
  "type": "multiselectSection",
  "content": {
    "AE Blyss": {
      "defaultValue": true,
    }
  }
}
```
