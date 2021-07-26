# ApiRoute.FavoritesRoute

Represents the `/favorites` CRUD routes.

``` swift
public enum FavoritesRoute: Equatable 
```

## Inheritance

`Equatable`

## Enumeration Cases

### `delete`

``` swift
case delete(id: UserFavorite.ID)
```

### `fetch`

``` swift
case fetch(userId: User.ID?)
```

### `fetchId`

``` swift
case fetchId(id: UserFavorite.ID)
```

### `insert`

``` swift
case insert(InsertRequest)
```

### `update`

``` swift
case update(id: UserFavorite.ID, update: UpdateRequest)
```
