# Request

The `Request` object represents incoming request with all handy properties and stuff.
Usually request is created in frameworks kernel, so there is no need to do it manually but if such case arises:

```php
    $request = new Request($session);
```

## Basic methods


 * `isAjax` - will return `true` if request was sent with `XMLHttpRequest` header
 * `baseName` - returns basename - if available,
 * `clientIp` - tries to resolve clients ip or his proxy
 * `controller` - will return controller resolved from route
 * `uri` - returns requested uri
 * `path` - returns requested path (relative to script location)
 * `referrer` - from where did request came
 * `language` - requested language (one with highest quality/priority in `Accept-Language` header)
 * `languages` - all accepted languages
 * `format` - requested format - mainly `null` - which means any format, handy for apis

## Headers and server

Request headers are available via the `::header()->get($header)` method, where `$header` is headers.
Header names are case insensitive, and there is no difference if its `-` or `_`.
Internally they are stored as lowercase string with `_`.
Eg: `$Request->header()->get('content_type')` will return the same as `$Request->header()->get('Content-Type')` and this would be value of `Content-Type` header or `null` if header not set.


Environment variables (`$_SERVER`) are accessible via `::server->get($server)` method. Their names are same as in `$_SERVER` superglobal. The `::server()->get('some_var')` method will return `null` if environment variable is not set.

## GET, POST, PUT and DELETE

To access query (`GET`) arguments use `::query()->get($key)` method
For `POST`, `PUT`, `DELETE` arguments call `::body()->get($key)` method.

Both methods allow access to multidimensional arrays in dot notation - just separate keys with `.` eg:

```php
    $yada = $request->body()->get('foo.bar.yada'); // $_POST['foo']['bar']['yada'];
```

Also both methods have second argument `$default` that holds value returned when requested key is not set - by default its `null`.
Below example will return `bar` if `foo` does not exists.

```php
    $yada = $request->body()->get('foo', 'bar);
```

## Console/CLI method

Framework can be run from console, just type:

```php
    php ./web/index.php [arguments]
```

First unnamed argument will be put in the `path` property and resolved by `Router` just like requested url.
All other arguments will be available in the same way as `GET` arguments.
Named arguments without value are treated as true flags.

 * `foo` - unnamed argument
 * `-foo` - named argument without value (resolved as `true`), to treat argument as named, there must be at least one `-`
 * `--foo=bar` - named argument with string value `bar`

Eg:

```php
    php ./web/index.php /foo/bar foo -bar --yada=yada
```

Will request `/foo/bar` route with arguments:

```php
    [
        0 => foo,
        'bar' => true,
        'yada' => 'yada'
    ]
```

## Files

The `::files()->get($key)` method grants access to `FilesBag`, which represents a little bit modified `$_FILES` superglobal.
Structure has been modified as follows:

    // <input type="file" name="foo[bar][yada]"/>
    $tmp_name = $_FILES['foo']['tmp_name']['bar']['yada'];
    $tmp_name = $Request->files()->get('foo.bar.yada.tmp_name'); // as $tmp_name = $_files['foo']['bar']['yada']['tmp_name'];

To upload file (to move uploaded file) from above field, just call:

    $Request->files()->uploaded('foo.bar.yada')->move('./some/directory/', 'newFileName');

The `::uploaded()` method returns instance of `UploadedFile` which simplifies file upload.

## Cookies and session

By default, framework uses its own session wrapper that - for compliance with `$_SESSION` and `$_COOKIE` superglobals - implemnent ArrayAccess interface.
If those are not passed in `::__constructor` - `Request` will use native superglobals.

    $request->session()->get($key, $default = null);
    $request->session()->set($key, $value);
    $request->cookie()->get($key, $default = null);
    $request->cookie()->set($key, $value);

Both session and cookie are available also as public properties `::session->get(..)`, `::cookie->get(..)`

## Additional methods

 * `method()` - returns request method
 * `schema()` - returns request protocol
 * `host()` - returns host on which request is handled
 * `dir()` - returns directory (relative to baseName)
