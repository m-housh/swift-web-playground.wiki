# UserFavorite

A simple user favorite. This was created to have a simple `User` relation.

``` swift
public struct UserFavorite: Codable, Equatable, Identifiable 
```

## Inheritance

`Codable`, `Equatable`, `Identifiable`

## Initializers

### `init(id:userId:description:)`

Create a new favorite.

``` swift
public init(
    id: UUID,
    userId: User.ID,
    description: String
  ) 
```

#### Parameters

  - id: The unique identifier of the favorite.
  - userId: The user's identifier that this favorite belongs to.
  - description: A description of the favorite.

## Properties

### `id`

The unique identifier of the favorite.

``` swift
public var id: UUID
```

### `userId`

The `User.ID` that the favorite belongs to.

``` swift
public var userId: User.ID
```

### `description`

A description of the favorite.

``` swift
public var description: String
```
