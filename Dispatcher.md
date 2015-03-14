# Event dispatcher

Event dispatchers task is notify subscribed listeners that some event was fired.
When event is fired, dispatcher checks if event is defined and has listeners.
If so - all listeners (either class or closure) are notified about event.

## Event listener

Anything callable can be an event listener.
Mostly its just a closure, but can be a class or anything else that fits into `callable`.
All registered listeners will be injected with instance of [[Container|Container.md]], `$subject` and `$message`.
The `subject` is an object, usually the one firing event (eg. exception), while `message` is a text associated with event (eg. exception message).

```php
    $listener = function(\Moss\Container\ContainerInterface $container, $subject = null, $message = null) {
        // some action
    }
```

There is also an `\Moss\Dispatcher\Listener` class.
To create such listener, that will call `method` with array of `arguments` on `component`.
Method and arguments are optional.

```php
    $listener = new \Moss\Dispatcher\Listener('component', 'method', $arguments);
```

Arguments are defined just like in [[Container|Container.md]] component's definitions, with two additional predefined components - `subject` and `message` same as injected to listeners.

To react to event call `get` method on defined listener.

```php
    $result = $listener->get($container, $subject, $message);
```

**Listener class is used to handle listeners coming from textual definitions - see [[Config|Config.md]]**

## Register listener to event

Register defined `$listener` to observe `foo` event:

```php
    $dispatcher = new \Moss\Dispatcher\Dispatcher($container);
    $dispatcher->register('foo', $listener);
```

Or register closure as event listener:

```php
    $dispatcher = new \Moss\Dispatcher\Dispatcher($container);
    $dispatcher->register('foo', function($container, $subject = null, $message = null) {
        return 'ClosureListenerResult';
    });
```

Or to multiple events:

```php
    $dispatcher->register(['foo', 'bar', 'yada'], $listener);
```

Generally order in which listeners are registered to event is same order in which they are called.
To change this, when registering listener set third argument `priority` that allows to change order - highest priority is `0`.

## Fire event

To fire `foo` event, call:

```php
    $dispatcher->fire('foo');
```

All defined listeners, that observe `foo` event will be notified.

## Stop

To stop other listeners from being notified, call `::stop()` method.

```php
    $dispatcher->stop();
```

No other listeners will be notified about ongoing event.

## Aspects

When `foo` event is fired, `dispatcher` actually fires three events (called _aspects_) - `foo:before`, `foo` and `foo:after` - in that order.
If any of those events, throws unhandled exception `foo:exception` will be fired - and no further listeners will be notified.
In case `foo:exception` has no listeners, exception will be rethrown.

In case of `:exception`, thrown exception is passed as the `$subject` and its message as `$message`.

Registering aspect listeners is identical as registering normal event, just remember aspect name postfix `:before`, `:after` and `:exception`.

## Framework events

Framework has few basic events, fired when kernel reaches specific point (in that order):

 * `kernel.request` - when received request,
 * `kernel.route` - when found route matching request
 * `kernel.controller` - just before calling controller
 * `kernel.response` - after receiving response from controller
 * `kernel.send` - just before sending response to client

There are additional three events, occurring when something went wrong:

 * `kernel.403` - fired when ForbiddenException is thrown,
 * `kernel.404` - fired when NotFoundException is thrown,
 * `kernel.500` - fired when other exception is thrown


