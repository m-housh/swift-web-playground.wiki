# siteMiddleware(environment:logger:)

Creates the full middleware suite that is responsible for parsing and responding to incoming request connections.
This combines a request logging middleware that will log incoming requests / routes, not-found middleware for handling
requests at paths that we don't accept / no how to handle, and the api-middleware that is used for interactions between the database.

``` swift
public func siteMiddleware(
  environment: ServerEnvironment,
  logger: Logger? = nil
) -> Middleware<StatusLineOpen, ResponseEnded, Prelude.Unit, Data> 
```

## Parameters

  - environment: The server environment values.
  - logger: An optional logger used for debugging and logging incoming requests.
