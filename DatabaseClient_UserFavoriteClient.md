# DatabaseClient.UserFavoriteClient

Represents the actions that can be taken on the user favorites table.

``` swift
public struct UserFavoriteClient 
```

## Initializers

### `init(delete:fetch:fetchId:insert:update:)`

Create a new user favorite database client.

``` swift
public init(
      delete: @escaping (UserFavorite.ID) -> EitherIO<Error, Void>,
      fetch: @escaping (User.ID?) -> EitherIO<Error, [UserFavorite]>,
      fetchId: @escaping (UserFavorite.ID) -> EitherIO<Error, UserFavorite>,
      insert: @escaping (InsertRequest) -> EitherIO<Error, UserFavorite>,
      update: @escaping (UpdateRequest) -> EitherIO<Error, UserFavorite>
    ) 
```

#### Parameters

  - delete: Function that deletes a user favorite from the database.
  - fetch: Function that fetchesall user favorites or all user favorites for the given user id from the database.
  - fetchId: Function that fetches a user favorite by id from the database.
  - insert: Function that inserts a new user favorite to the database.
  - update: Function that updates a user favorite in the database.

## Properties

### `delete`

Delete a user favorite from the database.

``` swift
public var delete: (UserFavorite.ID) -> EitherIO<Error, Void>
```

### `fetch`

Fetch all user favorites or all user favorites for the given user id from the database.

``` swift
public var fetch: (User.ID?) -> EitherIO<Error, [UserFavorite]>
```

### `fetchId`

Fetch a user favorite  by id from the database.

``` swift
public var fetchId: (UserFavorite.ID) -> EitherIO<Error, UserFavorite>
```

### `insert`

Insert a new user favorite to the database.

``` swift
public var insert: (InsertRequest) -> EitherIO<Error, UserFavorite>
```

### `update`

Update a user favorite in the database.

``` swift
public var update: (UpdateRequest) -> EitherIO<Error, UserFavorite>
```
