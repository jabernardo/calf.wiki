## Creating a new router

Instantiating a Calf Router is easy as 1, 2, 3

```php
<?php

require("./vendor/autoload.php");

use \Calf\HTTP\Router as Router;

$router = new Router();

```

and so running it.

```php
<?php

$response = $router->dispatch();

```