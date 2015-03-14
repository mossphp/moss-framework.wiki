# Request lifecycle

 1. Incoming request hits `./web/index.php` which is entry point for all requests, whether they are from browser or console,
 1. `App` is started and receives configuration (optional)
 1. Creates instances of the following components (available from `App` under lowercase names):
    * `Config` - where all framework configuration is held,
    * `Container` which provides access to other components and services,
    * `Dispatcher` - that handles all events and their listeners,
    * `Router` - responsible for URL handling,
    * `Request` - represents received request (with `Session`, `Cookie`),
    * `Session` - session wrapper
    * `Cookie` - cookie wrapper
 1. Before received request `Request` is passed to router - `kernel.request` event is fired,
 1. `Router` tries to match `Request` to one of registered `Route` instances, if found - fires `kernel.route` event, otherwise `kernel.404` is fired,
 1. Then `App` fires `kernel.controller` event, and calls controller from matching `Route` - either as closure or other callable,
 1. `Controller` returns instance of `ResponseInterface` `kernel.response` event is fired,
 1. Just before sending response back to user `App` fires `kernel.send` and returns response to `index.php` where it should be sent back tu user.

## Events

All internal kernel event handlers - ie those that handle above events - must return `null` or `ResponseInterface`.
When `null` is returned, nothing happens and frameworks works as mentioned above.
In case when `ResponseInterface` is returned - framework jumps to last step (just before `kernel.send`) and sends returned `Response` to user.

## Exceptions

When framework fails to fulfill request because requested route is missing or user has no access to requested resource an exception is thrown.

If route is missing - `NotFoundException` will be thrown.
All `NotFoundExceptions` are handled by firing `kernel.404` event.

In case missing access rights `ForbiddenException` is thrown, and `kernel.403` event is fired.

This is handy, because `ForbiddenException` and `NotFoundException` can be also used in other places to force requested behaviour.

Every other exception fires `kernel.500` event.
