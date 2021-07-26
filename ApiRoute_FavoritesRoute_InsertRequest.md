# ApiRoute.FavoritesRoute.InsertRequest

Represents the required properties to insert a new `UserFavorite`.

``` swift
public struct InsertRequest: Equatable, Codable 
```

## Inheritance

`Codable`, `Equatable`

## Initializers

### `init(description:userId:)`

``` swift
public init(description: String, userId: User.ID) 
```

## Properties

### `description`

``` swift
public let description: String
```

### `userId`

``` swift
public let userId: User.ID
```
