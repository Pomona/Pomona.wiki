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

## Nested resources (PROPOSAL)

When streaming JSON objects the following formats could be used:

* Line delimited JSON http://en.wikipedia.org/wiki/Line_Delimited_JSON
* Simple concatenated JSON http://en.wikipedia.org/wiki/JSON_Streaming

The disadvantage of these formats is that the full resulting document is not valid JSON.

A variant of the streaming line delimited JSON, which still remains a valid document:

```json
[
{"$id":"http://example.com/critters/213","name":"Jack Lantern"}
,{"$id":"http://example.com/critters/344","name":"Jack Lantern"}
]
```

The rules for interpreting this document as a stream:
* Ignore first line of `[`
* If line starts with `,` ignore it, and read the remaining part as a single JSON object.
* Ignore terminating `]`
