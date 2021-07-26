# User

A simple user that we store in the database that only has a name and an id.

``` swift
public struct User: Codable, Identifiable, Equatable 
```

## Inheritance

`Codable`, `Equatable`, `Identifiable`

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
