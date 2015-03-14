# Config

`Config` object contains frameworks configuration, from error handling options, through components to route definitions.

## Configuration array / bootstrap

`Moss` provides class for plain array configuration.
Configuration array must have appropriate structure, otherwise `ConfigException` will be thrown.
Therefore all implementations supporting different formats must return such structure.

Configuration is split into sections:

```php
    $arr = [
        'framework' => [],
        'container' => [],
        'dispatcher' => [],
        'router' => []
    ];
```

To access section:

```php
    $config = new \Moss\Config\Config(['section' => []]);
    $section = $config->get('section');
```

To access specific variable in section (in dot notation):

```php
    $config = new \Moss\Config\Config(['section' => ['some' => ['var' => 'var']]]);
    $var = $config->get('section.some.var');
```

Config also implements array access:

```php
    $config = new \Moss\Config\Config(['section' => ['some' => ['var' => 'var']]]);
    $var = $config['section']['some']['var'];
```

## Framework

There are three properties determining error reporting:

  * `framework.error.display` - if set to `true` will display errors - sets `ini_set('display_errors', true)`;
  * `framework.error.level` - reported error level sets `error_reporting()` to corresponding level, default `-1`;
  * `framework.error.detail` - if set to `false` will output only error message, if `true` - exception handler with verbose display will be used

Configuration of frameworks session wrapper is stored in `framework.session` property:

  * `framework.session.name` - session name, by default its `PHPSESSID`
  * `framework.session.cacheLimiter` - The cache limiter defines which cache control HTTP headers are sent to the client, by default its `''` - and turns off cache headers entirely

In configuration array, this section looks like this:

```php
    $arr = [
        'framework' => [
            'error' => [
                'display' => true,
                'level' => -1,
                'detail' => true
            ],
            'session' => [
                'name' => 'PHPSESSID',
                'cacheLimiter' => ''
            ]
        ]
    ];
```

## Container

Component definitions can be found in [[Container|Container.md]] section.
For detailed description of constructor and method arguments go to [[Container|Container.md]] chapter.

Full definition, `calls` section is optional and contains method names with arrays of arguments that will be called after instance is created.
  `shared` informs if instance is shared or not.

First component definition is an example of _textual_ representation that should be used in eg. _YAML_ configuration adapters.
Second is a component defined as callable.

```php
    $arr = [
        'container' => [
            'textualComponent' => [
                'component' => [
                    'class' => '\Some\Class\Name',
                    'arguments' => ['@request', 'other', 'arguments'],
                    'calls' => [
                        'method' => ['method', 'arguments']
                    ],
                ],
                'shared' => true
            ],
            'callableComponent' => [
                'component' => function (\Moss\Container\ContainerInterface $container) {
                    return new \stdClass();
                },
                'shared' => true
            ],
        ]
    ];
```

## Dispatcher & event listeners

The `dispatcher` section, holds list of all internal frameworks events.
For detailed description of method and method arguments go to [[Dispatcher|Dispatcher.md]] chapter.

Each event can have many listeners, first one is textual representation and second is a callable:

```php
    $arr = [
        'dispatcher' => [
            'event.name' => [
                [
                    'component' => 'componentName',
                    'method' => 'methodName',
                    'arguments' => ['@container', 'other', 'arguments']
                ],
                function(\Moss\Container\ContainerInterface $container) {
                        // do something else
                }
            ]
        ]
    ];
```

As listener supports form of aspect oriented programming, each event is internally split into:

```php
    $arr = [
        'dispatcher' => [
            'event.name:before' => [],
            'event.name' => [],
            'event.name:after' => [],
            'event.name:exception' => [],
        ]
    ]
```

## Route definitions

All routes are defined in `router` section. Its an array, where keys are route names, and their values contain route properties.
For detailed description of route definitions go to [[Router|Router.md]] chapter.

The simples route definition looks like this:

```php
    $arr = [
        'router' => [
            // for controller class
            'routeName' => [
                'pattern' => '/string-controller/',
                'controller' => '\Moss\Sample\SampleController::index',
            ],
            // same as above but as callable
            'routeName' => [
                'pattern' => '/callable-controller/',
                'controller' => array('\Moss\Sample\SampleController', 'index'),
            ],
            // for closure
            'otherRoute' => [
                'pattern' => '/closure-controller/',
                'controller' => function () {
                    return new \Moss\Http\Response\Response('Closure');
                }
            ]
        ]
    ];
```

Full route definition with sample values

```php
    $arr = array(
        'router' => array(
            'routeName' => array(
                'pattern' => '/{foo:\w}/({bar:\d})/',
                'controller' => '\Moss\Sample\SampleController::index',
                'arguments' => array(
                    'locale' => 'en',
                    'format' => 'json'
                ),
                'host' => null,
                'schema' => null,
                'methods' => []
            )
        )
    );
```

## Import

Config allows for importing data from other arrays.

```php
    $config = new \Moss\Config\Config();
    $config->import(['section' => ['some' => ['var' => 'var']]]);
```

Existing data will be overwritten, rest will be merged recursively.

Also there can be defined additional arrays that will be imported in `import` section

```php
    'import' => [
        'sample' => (array) require __DIR__ . '/../src/Moss/Sample/bootstrap.php'
    ],
```

This data will be imported and merged as mentioned above.
Since imported array has non-numeric key, all nodes in every imported section will be prefixed eg if prefix was `sample`.
For example, if and node name is `some_component` it would be prefixed with `sample` and available in configuration under `sample:some_component`

## Mode

Config also supports modes, that allow for changing configuration by deciding which parts should be imported.
By default there is no defined mode and data from `import` section will be imported.
When mode is set to `dev`, aside from `import` also `import_dev` section will be imported.

```php
    'import' => array(
        'sample' => (array) require __DIR__ . '/../src/Moss/Sample/bootstrap.php'
    ),
    'import_dev' => array(
        'sample' => (array) require __DIR__ . '/../src/Moss/Sample/bootstrap_dev.php'
    ),
```

Mode can be set via constructor or by calling `::mode($mode)` method.

## View

`Config` instance is available in `View` under `config` variable.
