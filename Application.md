## Creating a new Calf Application

Calf Application is just a wrapper for everything in Calf. The only difference is just it gives the Saddle (Dependency Container) to the route you have provided.

```php

<?php

require_once('vendor/autoload.php');

// Create a new Saddle (Dependency Injector)
$container = new \Calf\Saddle();

// More examples for our Saddle
$container->products = [
    'supplies'  => ['Pen'],
    'fruits'    => ['Apple', 'Pineapple']
];

$container->getProducts = function(\Calf\Saddle $c) {
    return $c->products;
};
// Let's instantiate our application
$app = new \Calf\App($container);

```

## Functions

### add `:void`
Add a new route to the application.

```php
// Our homepage
$home = new \Calf\HTTP\Route('/', function(\Calf\HTTP\Request $req, \Calf\HTTP\Response $res, array $args = []) {
    // $this->message is the data from our container
    $res->write($this->message);
    // Return response
    return $res;
}, ['GET', 'POST']);

$app->add($home);

```