# New JSON format

## Reason for new format

The first serialization was never really designed. It mostly works, and support for the legacy will be kept for some time in the future.

## Resource

A resource is represented as a JSON object having an `$id` and (mostly) a `$type` property specified.

Example:
```json
{
  "$id": "http://example.com/animals/1337",
  "$type": [ "Koala", "Animal" ],
  "name": "Krazy Koala",
  "parent": { "$ref": "http://example.com/animals/233" }
}
```

## Type specifier

The `$type` specifier MUST either be a JSON string or a JSON array. If `$type` is specified as an array every element MUST be a JSON string, and be parsed from highest to lowest priority.

## Resource reference

A reference to another resource is represented by a JSON object having a property "$ref" with a string value containing an URI.

Example:

```json
{ "$ref": "http://example.com/animals/233" }
```

A reference MAY contain a `$type` specifier, to facilitate for creating a proxy object of correct type.

```json
{
  "$type": [ "Bear", "Animal" ],
  "$ref": "http://example.com/animals/233"
}
```

## Etags

A resource MAY contain an `$etag` property for cache purposes and optimistic concurrency. The `$etag` value must be a JSON string.

```json
{
  "$id": "http://example.com/orders/233",
  "$type": [ "Order" ],
  "$etag": "SJjS7SbKOsIsVnWpLSKiu7==",
  "amount": 1337
}
```
## Value types

As JSON only has a limited set of primitive types other values must be contained in a wrapper explicitly specifying the type:

```json
{
  "$type": "Int64",
  "$value": "123456789123456"
}
```

This is only required when the value can be of any type (aka System.Object type in .NET). For properties of a resource that is already known to have a specific type this is required or recommended.
