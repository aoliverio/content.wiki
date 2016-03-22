# How to install

install using composer

```
composer require aoliverio/content
```

in config/bootstrap.php

```php
Plugin::load('Content', ['autoload' => true, 'routes' => true]);
```

create uploads dir in your app webroot

```
mkdir webroot/uploads
chmod -R 777 webroot/uploads
``` 

## Install database 

Create database using schema from /vendor/aoliverio/content/config/schema.sql.

## Call content dashboard

```
http://your-app-baseurl/content
```