# DatabaseClient.UserClient

Represents actions that can be taken on the users table in the database.

``` swift
public struct UserClient 
```

## Initializers

### `init(delete:fetch:fetchId:insert:update:)`

Create a new user database client.

``` swift
public init(
      delete: @escaping (User.ID) -> EitherIO<Error, Void>,
      fetch: @escaping () -> EitherIO<Error, [User]>,
      fetchId: @escaping (User.ID) -> EitherIO<Error, User>,
      insert: @escaping (InsertRequest) -> EitherIO<Error, User>,
      update: @escaping (UpdateRequest) -> EitherIO<Error, User>
    ) 
```

#### Parameters

  - delete: Function that deletes a user from the database.
  - fetch: Function that fetches all users from the database.
  - fetchId: Function that fetches a user by id from the database.
  - insert: Function that inserts a new user to the database.
  - update: Function that updates a user in the database.

## Properties

### `delete`

Delete a user from the database.

``` swift
public var delete: (User.ID) -> EitherIO<Error, Void>
```

### `fetch`

Fetch all users from the database.

``` swift
public var fetch: () -> EitherIO<Error, [User]>
```

### `fetchId`

Fetch a user by id from the database.

``` swift
public var fetchId: (User.ID) -> EitherIO<Error, User>
```

### `insert`

Insert a new user to the database.

``` swift
public var insert: (InsertRequest) -> EitherIO<Error, User>
```

### `update`

Update a user in the database.

``` swift
public var update: (UpdateRequest) -> EitherIO<Error, User>
```
