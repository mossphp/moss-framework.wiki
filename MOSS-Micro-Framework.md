For licence details see LICENCE.md

## About

_**Moss** - to relax or chill, the act of chilling_

`Moss` is a so called micro framework, providing basic tools that can be used to build simple and slightly bigger web pages or APIs.

So what's the difference between other micro frameworks?
`Moss` isn't some kind of cropped full stack framework, that was cut down to fit into _micro_ segment.
Neither one of those minimalistic, closure lovers :)

`Moss` was developed as a solution with small footprint, easily to extend, with as little dependencies as possible (actually - none).

But still, `Moss framework` wants to be _fashionable_ and follows trends: `closures`, `event dispatching`, `dependency injection`, `aspect oriented programming`.
Why there's no mention about `MVC`? Because `Moss` does not implement it. Instead - gives freedom to do it in your favorite way.

## Features

 * fully grown `Router`,
 * `Request` and `Response` objects (got http auth, and easy header management),
 * easy file upload trough `Request::file` methods
 * flash messages
 * dependency injection container
 * event dispatcher with `AOP`
 * closure and class controllers (that can be organized into bundles with flexible directory structure),
 * simple view that can be easily extended to use `Twig` (as package in composer)
 * and clean code and very loose coupling
 * and more to come

## Quickstart

Add to `composer.json`:

```json
	{
	    "require": {
	        "moss/framework": ">=1.0"
	    }
	}
```

Or execute from command line

```
php composer.phar require moss/framework
```

Then create entry file, eg `./web/index.php` containing:

```php
	<?php
	require __DIR__ . '/../vendor/autoload.php';

	$moss = new \Moss\Kernel\App();
	$moss->route('main', '/', function () { return 'Hello world'; });
	$moss->run()
	    ->send();
```

Or download simple demo app from [github](https://github.com/potfur/moss-demo-app)