# DatabaseClient.UserClient.UpdateRequest

Represents the data needed to update a user in the database.

``` swift
public struct UpdateRequest: Codable, Equatable, Identifiable 
```

## Inheritance

`Codable`, `Equatable`, `Identifiable`

## Initializers

### `init(id:name:)`

Create a new update user request.

``` swift
public init(
        id: User.ID,
        name: String?
      ) 
```

#### Parameters

  - id: The user's unique identifier in the database.
  - name: The user's updated name.

## Properties

### `id`

The user's unique identifier in the database.

``` swift
public let id: User.ID
```

### `name`

The user's updated name.

``` swift
public let name: String?
```
