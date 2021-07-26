# bootstrap(eventLoopGroup:)

Responsible for loading the server environment and dependencies prior to the server starting.

``` swift
public func bootstrap(
  eventLoopGroup: EventLoopGroup
) -> EitherIO<Error, ServerEnvironment> 
```

## Parameters

  - eventLoopGroup: The event loop group to run actions on.
