# EnvVars

Represents environment variables for the server environment.  These are loaded from the shell environment and / or an
`.playground-env` file located in the root directory of the application.  And also includes defaults if no values are found in either of
those locations.

``` swift
public struct EnvVars: Codable, Equatable 
```

Adding new values to this struct, also requires them to be added to the `Bootstrap/playground-env-example` file.

## Inheritance

`Codable`, `Equatable`

## Initializers

### `init(appEnv:baseUrl:databaseUrl:port:)`

Create a new `EnvVars`.

``` swift
public init(
    appEnv: AppEnv = .development,
    baseUrl: URL = URL(string: "http://localhost:8080")!,
    databaseUrl: String = "postgres://playground:playground@localhost:5432/playground_development",
    port: String = "8080"
  ) 
```

#### Parameters

  - appEnv: The application environment, i.e. (development / testing, etc.)
  - baseUrl: The base url, used by the router to create / parse urls.
  - databaseUrl: The database url used to connect to the database.
  - port: The port the application is running on.

## Properties

### `appEnv`

The application environment, i.e. (development / testing, etc.)

``` swift
public var appEnv: AppEnv
```

### `baseUrl`

The base url, used by the router to create / parse urls.

``` swift
public var baseUrl: URL
```

### `databaseUrl`

The database url used to connect to the database.

``` swift
public var databaseUrl: String
```

### `port`

The port the application is running on.

``` swift
public var port: String
```

### `testing`

<dl>
<dt><code>DEBUG</code></dt>
<dd>

``` swift
public static let testing 
```

</dd>
</dl>
