# Controller

Controller can be represented by callable or by object with action methods.
In both cases, returned value must implement `ResponseInterface`, otherwise exception will be thrown.

## As closure

If controller is represented by callable, the situation is simple, callable is injected with `App` instance and returns `ResponseInterface`.

```php
    function(\Moss\Kernel\AppAppInterface $app)
    {
        return new \Moss\Http\Response\Response('Hello world');
    }
```

## Class with actions

Similar thing happens in case of class controllers, `App` instance is injected into class constructor.
Therefore, action parameters can be used as needed, but must be optional, otherwise `App` won't be able to call such action.

    class SomeController
    {
        public function __controller(\Moss\Kernel\AppInterface $app)
        {
            // ...
        }

        public function some()
        {
            // ...
        }
    }

If controller has `::before()` and `::after(\Moss\Http\Response\ResponseInterface $Response = null)` methods, they will be called accordingly - before and after requested action.
