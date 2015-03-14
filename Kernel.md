# App

`App` short for `Application` and is the frameworks heart.
This is the place where everything happens - where incoming requests are handled and all defined components live.

Generally all configuration routes, components etc. will be read from configuration but sometime it is convenient to add it manually.
`App` providers few methods for fast definitions:

 * `::route($name, $pattern, $controller, $arguments = array(), $methods = array())` - to define routes
 * `::component($name, $definition, $shared = false)` - defines component or property stored in container
 * `::listener($event, $definition, $priority = null)` - defines listener for event

For example this will register route for `/`:
```php
    $app->route('main', '/', function () use (&$dispatchLoop) { return new Response('Hello World'); });
```

This example will add listeners for all kernel events:
```php
    $app->listener(
        [
            'kernel.request',
            'kernel.route',
            'kernel.controller',
            'kernel.response',
            'kernel.send',
            'kernel.403',
            'kernel.404',
            'kernel.500'
        ],
        function (ContainerInterface $container, $subject, $message, $eventName) use (&$dispatchLoop) {
            $dispatchLoop[] = $eventName;
        }
    );
    $app->listener(
        'kernel.send',
        function () use (&$dispatchLoop) {
            $output = '';
            $output .= PHP_EOL . '---' . PHP_EOL;
            $output .= implode(PHP_EOL, $dispatchLoop);
            $output .= PHP_EOL . '---' . PHP_EOL;
            echo nl2br($output);
        }
    );
```

And there is most important method `::run()` that will handle received request and return response (`ResponseInterface`).
So, handling request looks like this:

```php
    $app = new \Moss\Kernel\App();
    $app->run()->send();
```

Where `$config` is an instance of `ConfigInterface` containing your applications configuration.

And _fancy_ way:

```php
    (new \Moss\Kernel\App()->run()->send();
```

## Components & methods

Also, App provides easy access to components:

 * `::container()` - gives access to `\Moss\Container\ContainerInterface` instance
 * `::config()` - is for `\Moss\Config\ConfigInterface`
 * `::router()` - is `\Moss\Http\Router\RouterInterface` instance
 * `::dispatcher()` - gives access to `\Moss\Dispatcher\DispatcherInterface`
 * `::session()` - `\Moss\Http\Session\SessionInterface`
 * `::request()` - `\Moss\Http\Request\RequestInterface`

Every other component can be resolved trough `::get()` method.

```php
    $request = $app->get('foo');
```

There is also convenient method to fire events `::fire($event, $subject, $message)`:

```php
    $result = $app->fire($event, $comment, 'Comment added');
```
