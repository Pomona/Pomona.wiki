# New JSON format

## Reason for new format

The first serialization was never really designed. It mostly works, and support for the legacy will be kept for some time in the future.

## Resource

A resource is represented as a JSON object having an `$id` and (mostly) a `$type` property specified.

### Example:
```json
{
  "$id": "http://example.com/animals/1337",
  "$type": [ "Koala", "Animal" ],
  "name": "Krazy Koala",
  "parent": { "$ref": "http://example.com/animals/233" }
}
```

## Resource reference

A reference to another resource is represented by a JSON object having a property "$ref" with a string value containing an URI.

Example:

```
{ "$ref": "http://example.com/animals/233" }
```

