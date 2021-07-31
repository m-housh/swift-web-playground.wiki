# DatabaseClient

Represents all the database interactions for the application.

``` swift
public struct DatabaseClient 
```

## Initializers

### `init(users:favorites:migrate:shutdown:)`

Create a new database client.

``` swift
public init(
    users: UserClient,
    favorites: UserFavoriteClient,
    migrate: @escaping () -> EitherIO<Error, Void>,
    shutdown: @escaping () -> EitherIO<Error, Void>
  ) 
```

#### Parameters

  - users: The user client to use.
  - favorites: The user favorites client to use.
  - migrate: Perform migrations on the database.
  - shutdown: Shutdown the database connection.

## Properties

### `users`

Actions that can be taken on the users table.

``` swift
public var users: UserClient
```

### `favorites`

Actions that can be taken on the favorites table.

``` swift
public var favorites: UserFavoriteClient
```

### `migrate`

Perform migrations on the database.

``` swift
public var migrate: () -> EitherIO<Error, Void>
```

### `shutdown`

Shutdown the database connection.

``` swift
public var shutdown: () -> EitherIO<Error, Void>
```

### `failing`

<dl>
<dt><code>DEBUG</code></dt>
<dd>

``` swift
public static let failing 
```

</dd>
</dl>

## Methods

### `live(pool:)`

Creates the live implementation of a `DatabaseClient`.

``` swift
public static func live(
    pool: EventLoopGroupConnectionPool<PostgresConnectionSource>
  ) -> Self 
```

#### Parameters

  - pool: The event loop connection pool, used to connect to the database.

### `resetForTesting(pool:)`

<dl>
<dt><code>DEBUG</code></dt>
<dd>

``` swift
public func resetForTesting(pool: EventLoopGroupConnectionPool<PostgresConnectionSource>) throws
```

</dd>
</dl>
