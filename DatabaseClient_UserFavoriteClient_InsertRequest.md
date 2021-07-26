# DatabaseClient.UserFavoriteClient.InsertRequest

Represents the data required to insert a new user favorite to the database.

``` swift
public struct InsertRequest: Codable, Equatable 
```

## Inheritance

`Codable`, `Equatable`

## Initializers

### `init(userId:description:)`

Create a new insert request.

``` swift
public init(userId: User.ID, description: String) 
```

#### Parameters

  - userId: The user's identifier that the favorite belongs to.
  - description: The description of the user favorite.

## Properties

### `userId`

The user's identifier that the favorite belongs to.

``` swift
public let userId: User.ID
```

### `description`

The description of the user favorite.

``` swift
public let description: String
```
