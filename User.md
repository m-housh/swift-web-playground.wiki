# User

A simple user that we store in the database that only has a name and an id.

``` swift
public struct User: Codable, Identifiable, Equatable 
```

## Inheritance

`Codable`, `Equatable`, `Identifiable`

## Initializers

### `init(id:name:)`

Create a new user.

``` swift
public init(id: UUID, name: String) 
```

#### Parameters

  - id: The unique identifier of the user.
  - name: The user's name.

## Properties

### `id`

The unique identifier of the user.

``` swift
public var id: UUID
```

### `name`

The user's name.

``` swift
public var name: String
```
