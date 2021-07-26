# Types

  - [DatabaseBuilders](./DatabaseBuilders):
    A namespace for creating common sql builders, that can be extended to fit the needs of the caller.
  - [DatabaseCrud](./DatabaseCrud):
    A namespace for creating common database crud operations, used in database clients.
  - [EnvVars.AppEnv](./EnvVars_AppEnv):
    Represents the application environment.
  - [ApiRoute](./ApiRoute):
    Represents the api routes that we will serve in the application.
  - [ApiRoute.UsersRoute](./ApiRoute_UsersRoute):
    Represents the `/users` CRUD routes.
  - [ApiRoute.FavoritesRoute](./ApiRoute_FavoritesRoute):
    Represents the `/favorites` CRUD routes.
  - [DatabaseClient](./DatabaseClient):
    Represents all the database interactions for the application.
  - [DatabaseClient.UserClient](./DatabaseClient_UserClient):
    Represents actions that can be taken on the users table in the database.
  - [DatabaseClient.UserClient.InsertRequest](./DatabaseClient_UserClient_InsertRequest):
    Represents the data needed to insert a new user to the database.
  - [DatabaseClient.UserClient.UpdateRequest](./DatabaseClient_UserClient_UpdateRequest):
    Represents the data needed to update a user in the database.
  - [DatabaseClient.UserFavoriteClient](./DatabaseClient_UserFavoriteClient):
    Represents the actions that can be taken on the user favorites table.
  - [DatabaseClient.UserFavoriteClient.InsertRequest](./DatabaseClient_UserFavoriteClient_InsertRequest):
    Represents the data required to insert a new user favorite to the database.
  - [DatabaseClient.UserFavoriteClient.UpdateRequest](./DatabaseClient_UserFavoriteClient_UpdateRequest):
    Represents the data required to update a user favorite in the database.
  - [EnvVars](./EnvVars):
    Represents environment variables for the server environment.  These are loaded from the shell environment and / or an
    `.playground-env` file located in the root directory of the application.  And also includes defaults if no values are found in either of
    those locations.
  - [ApiError](./ApiError):
    Represents errors that are thrown from the api. By wrapping an error that was thrown
    and allowing it to be codable to be sent for debugging.
  - [ApiRoute.UsersRoute.InsertRequest](./ApiRoute_UsersRoute_InsertRequest):
    Represents the required properties to insert a new `User`.
  - [ApiRoute.UsersRoute.UpdateRequest](./ApiRoute_UsersRoute_UpdateRequest):
    Represents the required properties to update a `User`.
  - [ApiRoute.FavoritesRoute.InsertRequest](./ApiRoute_FavoritesRoute_InsertRequest):
    Represents the required properties to insert a new `UserFavorite`.
  - [ApiRoute.FavoritesRoute.UpdateRequest](./ApiRoute_FavoritesRoute_UpdateRequest):
    Represents the required properties to update a `UserFavorite`.
  - [User](./User):
    A simple user that we store in the database that only has a name and an id.
  - [UserFavorite](./UserFavorite):
    A simple user favorite. This was created to have a simple `User` relation.
  - [ServerEnvironment](./ServerEnvironment):
    Holds the server environment values that can be used by middleware's.  Gives access to the
    database client, the environment variables, and the router.

# Global Functions

  - [pathParam(*:​*:​)](./pathParam\(____\)):
    A convenience for parsing a path parameter then chaining to a router.
  - [pathParam(*:​*:​)](./pathParam\(____\)):
    A convenience for parsing a path parameter then chaining to a router.
  - [bootstrap(eventLoopGroup:​)](./bootstrap\(eventLoopGroup_\)):
    Responsible for loading the server environment and dependencies prior to the server starting.
  - [router(pathPrefix:​decoder:​encoder:​)](./router\(pathPrefix_decoder_encoder_\)):
    Creates the final router used for matching all the routes we know how to handle in the application.  It can be provided
    an optional path prefix to match on.  The path prefix is expected to be either nil or a non-empty array of strings.
  - [siteMiddleware(environment:​logger:​)](./siteMiddleware\(environment_logger_\)):
    Creates the full middleware suite that is responsible for parsing and responding to incoming request connections.
    This combines a request logging middleware that will log incoming requests / routes, not-found middleware for handling
    requests at paths that we don't accept / no how to handle, and the api-middleware that is used for interactions between the database.

# Extensions

  - [EitherIO](./EitherIO)
  - [EventLoopGroupConnectionPool](./EventLoopGroupConnectionPool)
  - [PartialIso](./PartialIso)
  - [PostgresDatabase](./PostgresDatabase)
  - [Router](./Router)
  - [SQLQueryBuilder](./SQLQueryBuilder)
  - [SQLQueryFetcher](./SQLQueryFetcher)
  - [String](./String)
