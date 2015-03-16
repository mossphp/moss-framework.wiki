# Router

Routers responsibility is to translate incoming requests into controller calls with incoming query arguments.
 And the other way - to create URL from route name and arguments.

## Declaring route

First, route pointing to controller `controller` with two arguments: required `foo` limited to digits and optional `bar` that accepts anything:

```php
    $route = new \Moss\Http\Router\Route('/{foo:\d}/({bar})', 'controller');
```

Set argument default values eg. route `/some-title/` should point to entry with `id = 1`:
This value `id` will be available just like it would be a query argument 

```php
    $route = new \Moss\Http\Router\Route('/some-title/)', 'controller', ['id' => 1]);
```

### Declaring route in configuration

In configuration routes can be created in the same way as above, but also as array:

```php
    'routeName' => [
        'pattern' => '/{foo:\d}/({bar})',
        'controller' => 'controller'
    ]
```

To learn more about defining routes in configuration go to [[Config|Config]]


### Controller

Each of such defined controller will receive `App` instance as first and only argument.
Actions do not receive any predefined arguments.
More about [[Controllers|Controller]]

Controller can be defined in different ways.
As closure:

```php
    $route = new \Moss\Http\Router\Route('/', function() { ... });
```

Or as something callable:

```php
    function someController() { ... }
    
    $route = new \Moss\Http\Router\Route('/', 'someController'); // function name
```

And as class with methods:

```php
    class SomeController {
        static public function someAction() { ... }
        public function otherAction() { ... }
        public function __invoke() { ... }
    }

    $route = new \Moss\Http\Router\Route('/', ['SomeController', 'someAction']; // static action
    $route = new \Moss\Http\Router\Route('/', [new SomeController(), 'someAction']; // method of existing instance
    $route = new \Moss\Http\Router\Route('/', new SomeController(); // object as callable
```

There is better way to define controllers:

```php
    $route = new \Moss\Http\Router\Route('/{foo:\d}/({bar})', '\Some\Controller@some');
```

Or as closure

```php
    $route = new \Moss\Http\Router\Route('/', function() { ... });
```

### Limiting route - domain

Limited to domain:

```php
    $route = new \Moss\Http\Router\Route('/some-title/)', 'controller');
    $route->host('foo.com');
```

Limited to sub domain:

```php
    $route = new \Moss\Http\Router\Route('/some-title/)', 'controller');
    $route->host('sub.foo.com');
```

Or if we do not want to specify domain:

```php
    $route = new \Moss\Http\Router\Route('/some-title/)', 'controller');
    $route->host('sub.{basename}');
```

### Limiting route - method

Limited methods:

```php
    $route = new \Moss\Http\Router\Route('/some-title/)', 'controller');
    $route->methods(array('POST'));
```

Or in constructor:

```php
    $route = new \Moss\Http\Router\Route('/some-title/)', 'controller', array('id' => 1), array('GET'));
```

**Method names are case insensitive**.

### Limiting route - schema

Limited schema:

```php
    $route->schema('HTTP');
```

**Schema names are case insensitive**.

## Register route

Create router and register routes:

```php
    $route = new \Moss\Http\Router\Route('/{foo:\w}/({bar:\d})/', $controller);

    $router = new Router();
    $router->register('routeName', $route);
```

## Match request to route

Match request - if matching route is found, controller from matching route is returned. Otherwise RouterException is thrown.

```php
    $controller = $router->match(new Request());
```

## Generate URL from route

To generate URL

```php
    $url = $router->make('routeName', array('foo' => 'foo'));
```

This will will return URL - if corresponding route exists, otherwise exception will be thrown
