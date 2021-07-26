# Extensions on Router

## Properties

### `uuid`

``` swift
public static var uuid: Router<UUID> 
```

## Methods

### `` `case`(_:chainingTo:) ``

Useful when embedding a router inside of another one.

``` swift
public static func `case`<B>(
    _ casePath: CasePath<A, B>,
    chainingTo router: Router<B>
  ) -> Router 
```

#### Parameters

  - casePath: The case path to match the route on.
  - next: The router used to parse / create the input to embed in the case path.

### `` `case`(_:chainingTo:) ``

Useful when embedding a router inside of another one.

``` swift
public static func `case`<B>(
    _ casePath: CasePath<A, B>,
    chainingTo router: @escaping () -> Router<B>
  ) -> Router 
```

#### Parameters

  - casePath: The case path to match the route on.
  - next: The router used to parse / create the input to embed in the case path.

### `chaining(_:)`

Convenience for creating a router out of an array of routers that do the actual request handling.

``` swift
public static func chaining<A>(_ routers: [Router<A>]) -> Router<A> 
```

#### Parameters

  - routers: The routers responsible for handling the routing.

### `chaining(_:)`

Convenience for creating a router out of an array of routers that do the actual request handling.

``` swift
public static func chaining<A>(_ routers: Router<A>...) -> Router<A> 
```

#### Parameters

  - routers: The routers responsible for handling the routing.

### `chaining(to:)`

``` swift
public func chaining<B>(to router: Router<B>) -> Router<(A, B)> 
```

### `chaining(to:)`

``` swift
public func chaining<B>(to router: @escaping () -> Router<B>) -> Router<(A, B)> 
```

### `delete(_:at:chainingTo:)`

Create a router that matches an incoming DELETE request.

``` swift
public static func delete<B>(
    _ casePath: CasePath<A, B>,
    at path: NonEmptyArray<String>? = nil,
    chainingTo router: Router<B>
  ) -> Router 
```

#### Parameters

  - casePath: The case path to match the route on.
  - path: Any potential path components to match the route against.
  - router: The router used to parse / create the input to embed in the case path.

### `delete(_:at:chainingTo:)`

Create a router that matches an incoming DELETE request.

``` swift
public static func delete<B>(
    _ casePath: CasePath<A, B>,
    at path: NonEmptyArray<String>? = nil,
    chainingTo router: @escaping () -> Router<B>
  ) -> Router 
```

#### Parameters

  - casePath: The case path to match the route on.
  - path: Any potential path components to match the route against.
  - router: The router used to parse / create the input to embed in the case path.

### `get(_:at:)`

Create a router that matches an incoming GET request.

``` swift
public static func get(
    _ casePath: CasePath<A, Void>,
    at path: NonEmptyArray<String>? = nil
  ) -> Router 
```

#### Parameters

  - casePath: The case path to match the route on.
  - path: Any potential path components to match the route against.

### `get(_:at:chainingTo:)`

Create a router that matches an incoming GET request.

``` swift
public static func get<B>(
    _ casePath: CasePath<A, B>,
    at path: NonEmptyArray<String>? = nil,
    chainingTo router: @escaping () -> Router<B>
  ) -> Router 
```

#### Parameters

  - casePath: The case path to match the route on.
  - path: Any potential path components to match the route against.
  - router: The router used to parse / create the input to embed in the case path.

### `get(_:at:chainingTo:)`

Create a router that matches an incoming GET request.

``` swift
public static func get<B>(
    _ casePath: CasePath<A, B>,
    at path: NonEmptyArray<String>? = nil,
    chainingTo router: Router<B>
  ) -> Router 
```

#### Parameters

  - casePath: The case path to match the route on.
  - path: Any potential path components to match the route against.
  - router: The router used to parse / create the input to embed in the case path.

### `post(_:at:chainingTo:)`

Create a router that matches an incoming POST request.

``` swift
public static func post<B>(
    _ casePath: CasePath<A, B>,
    at path: NonEmptyArray<String>? = nil,
    chainingTo router: @escaping () -> Router<B>
  ) -> Router 
```

#### Parameters

  - casePath: The case path to match the route on.
  - path: Any potential path components to match the route against.
  - router: The router used to parse / create the input to embed in the case path.

### `post(_:at:chainingTo:)`

Create a router that matches an incoming POST request.

``` swift
public static func post<B>(
    _ casePath: CasePath<A, B>,
    at path: NonEmptyArray<String>? = nil,
    chainingTo router: Router<B>
  ) -> Router 
```

#### Parameters

  - casePath: The case path to match the route on.
  - path: Any potential path components to match the route against.
  - router: The router used to parse / create the input to embed in the case path.
