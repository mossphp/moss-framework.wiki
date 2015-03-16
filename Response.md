# Response

`Response` represents all the things that are sent to users in response to his `Request`.
This means that every time that something is sent back to user it must be represented as `Request`

Sending `Response` to client:

```php
    $response = new \Moss\Http\Response\Response($responseContent);
    $response->send();
```

This will output HTML response (`Content-Type: text/html`) with `status code` `200` (`OK`) and content equal to `$responseContent`.

## Content type & Status

When creating responses, you set (your own or default values) `Content-Type` and its `status code`.
Content type defines what response returns to user, if it is plain text, HTML or PDF.
While `status code` defines what response means, eg: `200` means everything is `OK`, `404` means `Not Found`, `500` server error, and so on.

## Additional headers

To add, change or remove header from response use `::header($header, $value)` method:

```php
    $response->header()->set('Content-Type', 'text/plain'); // set header
    $response->header()->set('Content-Type', 'text/html'); // overwrite previous
```

To remove header

```php
    $response->header()->remove('Content-Type');
```

To retrieve header:

```php
    $header = $response->header()->get('Content-Type');
    $header = $response->header()->get('Content-Type', 'default-value-when-header-does-not-exist');
```

There are tree convenient methods to set caching:

 * `::makeNoCache()` setting `Cache-Control` to `no-cache`, same to `Pragma` - this is default value
 * `::makePublic()` setting `Cache-Control` and `Pragma` to `public`
 * `::makePrivate()` same as above but sets `private`
 
## Cookies

Response also handles cookies that are sent back to user.
Cookies are handled in similar way as headers:

```php
    $cookie = new \Moss\Http\Response\Cookie('ping', 'pong', 3600, '/', null, true, true);
    $response->cookies()->set($cookie);
```

To retrieve above cookie:

```php
    $response->cookies()->get('ping');
```

You can also specify your keys for cookies:

```php
    $cookie = new \Moss\Http\Response\Cookie('ping', 'pong', 3600, '/', null, true, true);
    $response->cookies()->set('pingpong', $cookie);
    $cookie = $response->cookies()->get('pingpong');
```

## Redirect

There is different response object - `RedirectResponse`. Its purpose is to redirect user to other URL.

```php
    $redirect = new \Moss\Http\Response\RedirectResponse('http://google.com');
    $redirect->send();
```

`RedirectResponse` extends `Response`, main difference are: `::__construct($address, $delay = 0)` and `::address($address = null)`, `::delay($delay = null)`

If uses `Location` and `Refresh` headers to redirect user.
The `Location` header redirects immediately, while `Refresh` is used when `delay` is set.
