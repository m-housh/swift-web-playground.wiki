# DatabaseBuilders

A namespace for creating common sql builders, that can be extended to fit the needs of the caller.

``` swift
public enum DatabaseBuilders 
```

## Methods

### `delete(id:from:on:idColumn:)`

Creates an `SQLDeleteBuilder` that can be extended or executed later.

``` swift
public static func delete<ID>(
    id: ID,
    from table: SQLExpression,
    on pool: EventLoopGroupConnectionPool<PostgresConnectionSource>,
    idColumn: SQLExpression = SQLIdentifier("id")
  ) -> SQLDeleteBuilder
  where ID: Encodable 
```

#### Parameters

  - id: The id of the model to delete from the database.
  - table: The table identifier to delete the model from.
  - pool: The connection pool to run the request on.
  - idColumn: The id column identifier, defaults to "id".

### `fetch(from:on:returning:)`

Creates an `SQLSelectBuilder` that can be extended or executed later.

``` swift
public static func fetch(
    from table: SQLExpression,
    on pool: EventLoopGroupConnectionPool<PostgresConnectionSource>,
    returning columns: NonEmptyArray<String> = .init(.all)
  ) -> SQLSelectBuilder 
```

Typically used to fetch all / a list of models from the database.

#### Parameters

  - table: The table identifier to fetch the model from.
  - pool: The connection pool to run the request on.
  - columns: The columns to return from the table, defaults all columns.

### `fetchId(id:from:on:idColumn:returning:)`

Creates an `SQLSelectBuilder` that can be extended or executed later.

``` swift
public static func fetchId<ID>(
    id: ID,
    from table: SQLExpression,
    on pool: EventLoopGroupConnectionPool<PostgresConnectionSource>,
    idColumn: SQLExpression = SQLIdentifier("id"),
    returning columns: NonEmptyArray<String> = .init(.all)
  ) -> SQLSelectBuilder
  where ID: Encodable 
```

Used to fetch a specific model by id.

#### Parameters

  - id: The id of the model to delete from the database.
  - table: The table identifier to fetch the model from.
  - pool: The connection pool to run the request on.
  - idColumn: The id column identifier, defaults to "id".
  - columns: The columns to return from the table, defaults all columns.

### `insert(inserting:to:on:)`

Creates an `SQLInsertBuilder` that can be extended or executed later.

``` swift
public static func insert<Insert>(
    inserting model: Insert,
    to table: SQLExpression,
    on pool: EventLoopGroupConnectionPool<PostgresConnectionSource>
  ) throws -> SQLInsertBuilder
  where Insert: Encodable 
```

Used to insert a new model.

#### Parameters

  - model: The model to insert in the database.
  - table: The table identifier to insert the model.
  - pool: The connection pool to run the request on.
  - idColumn: The id column identifier, defaults to "id".

### `update(updating:table:on:idColumn:)`

Creates an `SQLSelectBuilder` that can be extended or executed later.

``` swift
public static func update<Update>(
    updating model: Update,
    table: SQLExpression,
    on pool: EventLoopGroupConnectionPool<PostgresConnectionSource>,
    idColumn: SQLExpression = SQLIdentifier("id")
  ) throws -> SQLUpdateBuilder
  where Update: Encodable, Update: Identifiable, Update.ID: Encodable 
```

Used to fetch a specific model by id.

#### Parameters

  - id: The id of the model to update in the database.
  - table: The table identifier to update the model on.
  - pool: The connection pool to run the request on.
  - idColumn: The id column identifier, defaults to "id".
