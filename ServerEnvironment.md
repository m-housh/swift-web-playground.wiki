# ServerEnvironment

Holds the server environment values that can be used by middleware's.  Gives access to the
database client, the environment variables, and the router.

``` swift
public struct ServerEnvironment 
```

## Initializers

### `init(database:envVars:router:)`

Create a new `ServerEnvironment`.

``` swift
public init(
    database: DatabaseClient,
    envVars: EnvVars,
    router: Router<ApiRoute>
  ) 
```

#### Parameters

  - database: The database client to use for interacting with the database.
  - envVars: The environment variables loaded from the shell / file / defaults.
  - router: The router that knows how to parse incoming requests to types that we can work with to create responses.

## Properties

### `database`

The database client to use for interacting with the database.

``` swift
public var database: DatabaseClient
```

### `envVars`

The environment variables loaded from the shell / file / defaults.

``` swift
public var envVars: EnvVars
```

### `router`

The router that knows how to parse incoming requests to types that we can work with to create responses.

``` swift
public var router: Router<ApiRoute>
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
