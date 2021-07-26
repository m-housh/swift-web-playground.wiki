# router(pathPrefix:decoder:encoder:)

Creates the final router used for matching all the routes we know how to handle in the application.  It can be provided
an optional path prefix to match on.  The path prefix is expected to be either nil or a non-empty array of strings.

``` swift
public func router(
  pathPrefix: NonEmptyArray<String>? = nil,
  decoder: JSONDecoder,
  encoder: JSONEncoder
) -> Router<ApiRoute> 
```

If you wanted to prefix the routes to match `/api/v1/{ route }`.

``` 
  let serverRouter = router(pathPrefix: .init("api", "v1"), decoder: .init(), encoder: .init())
```

## Parameters

  - pathPrefix: An optional path prefix to match on.
  - decoder: The json decoder used for decoding data.
  - encoder: The json encoder used for encoding data.
