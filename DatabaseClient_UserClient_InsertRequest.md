# DatabaseClient.UserClient.InsertRequest

Represents the data needed to insert a new user to the database.

``` swift
public struct InsertRequest: Codable, Equatable 
```

## Inheritance

`Codable`, `Equatable`

## Initializers

### `init(name:)`

Create a new insert user request.

``` swift
public init(name: String) 
```

#### Parameters

  - name: The user's name.

## Properties

### `name`

The user's name.

``` swift
public let name: String
```
