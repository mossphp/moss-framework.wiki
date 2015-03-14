# Dependency Injection Container

Sometimes referred to as _Service Container_. DI Container is something that combines repository and factory into one object.
Its main task is to create instances of components with all dependencies when they are needed.
Also, container controls number of instances (one _shared instance_ or multiple) and can hold additional properties.

It can be said that DI Container replaces singletons and global variables.

## Component represented as closure

Just create a function that returns object instance.
If component depends on other components, just add `$container` as first argument and call them:

```php
    $component = function(\Moss\Container\ContainerInterface $container) {
        return $container->get('request')->isAjax();
    }
```

## Component represented as callable class

Create component definition for class `Foo` with array containing constructor arguments `arguments`.
Third argument contains all methods that will be called after creating instance.

```php
    $calls = [
        'method1' => ['array', 'of', 'arguments']
        'method2' => ['array', 'of', 'arguments']
    ];
    $component = new \Moss\Container\Component('Foo', $arguments, $calls);
```

**Order of elements in argument arrays must correspond to constructor/method arguments.**

To reference other component as argument use prefix `@`, eg.:

```php
    $component = new \Moss\Container\Component('Foo', ['@Bar']);
```

Component retrieval is performed by calling `get()` method:

```php
    $component = new \Moss\Container\Component('Foo');
    $Foo = $component->get($container);
```

**Component class is used to handle component creation from textual definitions - see [[Config|Config.md]]**

## Register component, closure, value or instance

Container can register following component types.

_callable_ or _closure_ under `componentName`:

```php
    $container = new \Moss\Container\Container();
    $container->register('closureName', $callableInstance);

    $container->register('closureName', function(\Moss\Container\ContainerInterface $container) {
        return 'closureBody';
    });
```

_value_ under `valueName`:

```php
    $container = new \Moss\Container\Container();
    $container->register('valueName', 'SomeValue');
```

or some _instance_ for later use:

```php
    $obj = new \stdClass();

    $container = new \Moss\Container\Container();
    $container->register('someInstance', $obj);
```

## Shared

Each component definition can be set as **shared**.

```php
    $container = new \Moss\Container\Container();
    $container->register('sharedComponent', $component, true);
```

If so, after first call their instances are preserved and returned by reference in future calls.
As a result - there can be only one instance of shared definition (just like singleton but better).
For example, `Config`, `Router` and `Request` are registered as shared components, but the `View` may have any number of instances.

**It is important to remember that _values_ and registered _instances_ are always shared**.

## Component retrieval

Just call `$component = $container->get('componentIdentifier');` and that's it.
E.g.:

```php
    $container = new \Moss\Container\Container();
    $container->register('request', new Request());
    $request = $container->get('Request');
    if($Request->isAjax()) {
        echo 'Its Ajax request';
    }
```

To access some values stored in container:

```php
    $container = new \Moss\Container\Container();
    $container->register('database', ['user' => 'foo', 'pass' => 'bar', 'table' => 'yada']);
    $db = $container->get('database'); // ['user' => 'foo', 'pass' => 'bar', 'table' => 'yada'];
```

Or go even deeper:

```php
    $container = new \Moss\Container\Container();
    $container->register('database', ['user' => 'foo', 'pass' => 'bar', 'table' => 'yada']);
    $dbUser = $container->get('database.user'); // foo
```

## Framework components

Framework by default registers the following components:

 * `Config` - configuration instance (_shared_),
 * `Dispatcher` - event dispatcher (_shared_)
 * `Request` - received request (_shared_)
 * `Router` - router instance (_shared_)
 * `Session` - session wrapper instance (_shared_)

 and of course `container` itself, all under lowercase names (eg. `config` for `Config`)

Also there is `View` component (not registered by default) - simple plain php template handler.
It can be easily changed to Twig view with `moss/twig-bridge` component.
Both implement same interface, so changes are limited only to templates.
