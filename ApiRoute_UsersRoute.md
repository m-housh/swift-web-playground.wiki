# ApiRoute.UsersRoute

Represents the `/users` CRUD routes.

``` swift
public enum UsersRoute: Equatable 
```

## Inheritance

`Equatable`

## Enumeration Cases

### `delete`

``` swift
case delete(id: User.ID)
```

### `fetch`

``` swift
case fetch
```

### `fetchId`

``` swift
case fetchId(id: User.ID)
```

### `insert`

``` swift
case insert(InsertRequest)
```

### `update`

``` swift
case update(id: User.ID, update: UpdateRequest)
```
