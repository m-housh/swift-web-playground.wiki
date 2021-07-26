# pathParam(\_:\_:)

A convenience for parsing a path parameter then chaining to a router.

``` swift
public func pathParam<A, B>(
  _ parameter: PartialIso<String, A>,
  _ router: Router<B>
) -> Router<(A, B)> 
```

## Parameters

  - parameter: The partial isomorphism to parse the path parameter.
  - router: The next router in the chain.

# pathParam(\_:\_:)

A convenience for parsing a path parameter then chaining to a router.

``` swift
public func pathParam<A, B>(
  _ parameter: PartialIso<String, A>,
  _ router: @escaping () -> Router<B>
) -> Router<(A, B)> 
```

## Parameters

  - parameter: The partial isomorphism to parse the path parameter.
  - router: The next router in the chain.
