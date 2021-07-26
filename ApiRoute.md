# ApiRoute

Represents the api routes that we will serve in the application.

``` swift
public enum ApiRoute: Equatable 
```

## Inheritance

`Equatable`

## Enumeration Cases

### `users`

The `/users` routes.

``` swift
case users(UsersRoute)
```

### `favorites`

The `/favorites` routes.

``` swift
case favorites(FavoritesRoute)
```
