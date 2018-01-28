## index.php

Make sure to have your copy of `calf`.

```php
<?php

require("vendor/autoload.php");

$router = new \Calf\HTTP\Router();

$home = new \Calf\HTTP\Route('/', function($req, $res) {
        return $res->set('Hello World!');
    });

$router->add($home);

$router->dispatch();

```

## .htaccess

In order to work, Calf is using Web Servers URL rewriting engine so you'll need to configure one.

> Don't know how to configure one? Click [.htaccess](http://www.htaccess-guide.com/).

Here is a basic sample configuration:

```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ index.php [QSA,L]
```

## Up and Running

Test your `Hello World` application using PHPs built-in Web Server.

```sh

php -S localhost:8888 index.php

```

Visit `localhost:8888` in your favorite browser and see your application `Up and Running`.



