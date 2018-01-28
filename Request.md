## is `:boolean`
Check if request variable are set.

### Parameters:
- `$requests`:`mixed` - HTTP Request Method (default `null`)

```php
$home = new Route('/', function(Request $req, Response $res, array $args) {
    if ($req->is('new-user')) {
        $res->setCookie(['Hello'=>'World']);
    }
    return $res->set('Hello World');
});
```

## isMethod `:boolean`
Check if provided HTTP request method is set.

### Parameters:
- `$method`:`string` - HTTP Method

```php
$home = new Route('/', function(Request $req, Response $res, array $args) {
    if ($req->isMethod('POST')) {
        $res->setCookie(['Hello'=>'World']);
    }
    return $res->set('Hello World');
});
```

## get `:array`
Get specified or all HTTP requests.

### Parameters:
- `$requests`:`mixed` - HTTP Request Method (default `null`)

```php
$home = new Route('/', function(Request $req, Response $res, array $args) {
    return $req->get(["name"]);
});
```
## getMethod `:string`
Get HTTP Request method.

## getURL `:string`
Get HTTP Request URI.

## getHeader `:string`
Get specified HTTP Request header.

## getHeaders `:array`
Get HTTP Request headers.

