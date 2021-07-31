# ApiError

Represents errors that are thrown from the api. By wrapping an error that was thrown
and allowing it to be codable to be sent for debugging.

``` swift
public struct ApiError: Codable, Error, Equatable, LocalizedError 
```

## Inheritance

`Codable`, `Equatable`, `Error`, `LocalizedError`

## Initializers

### `init(error:file:line:)`

Create a new api error.

``` swift
public init(
    error: Error,
    file: StaticString = #fileID,
    line: UInt = #line
  ) 
```

#### Parameters

  - error: The error that was thrown / we are wrapping.
  - file: The file it was thrown from.
  - line: The line it was thrown from.

## Properties

### `errorDump`

The wrapped error dump.

``` swift
public let errorDump: String
```

### `file`

The file it was thrown from.

``` swift
public let file: String
```

### `line`

The line it was thrown from.

``` swift
public let line: UInt
```

### `message`

The error message.

``` swift
public let message: String
```

### `errorDescription`

``` swift
public var errorDescription: String? 
```

## Methods

### `testing(file:line:)`

<dl>
<dt><code>DEBUG</code></dt>
<dd>

``` swift
public static func testing(
    file: StaticString = #fileID,
    line: UInt = #line
  ) -> Self 
```

</dd>
</dl>
