# How to install

install using composer

```
composer require aoliverio/content
```

in config/bootstrap.php

```php
Plugin::load('Content', ['autoload' => true, 'routes' => true]);
```

## Install database 

Create database using schema from /vendor/aoliverio/content/config/schema.sql.

## Call content dashboard

```
http://your-app-baseurl/content
```