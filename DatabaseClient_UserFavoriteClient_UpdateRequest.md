# DatabaseClient.UserFavoriteClient.UpdateRequest

Represents the data required to update a user favorite in the database.

``` swift
public struct UpdateRequest: Codable, Equatable, Identifiable 
```

## Inheritance

`Codable`, `Equatable`, `Identifiable`

## Initializers

### `init(id:description:)`

Create a new update favorites request.

``` swift
public init(id: UserFavorite.ID, description: String?) 
```

#### Parameters

  - id: The unique identifier of the user favorite in the database.
  - description: The updated description of the user favorite.

## Properties

### `id`

The unique identifier of the user favorite in the database.

``` swift
public let id: UserFavorite.ID
```

### `description`

The updated description of the user favorite.

``` swift
public let description: String?
```
