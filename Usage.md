Functionality and class API are similar to Laravel.

Each config value will be prefixed by the filename.

```php
<?php

require 'vendor/autoload.php';

$loader = new \Phig\ConfigLoader();
$config = $loader->read(__DIR__.'/config');

$timezone = $config['app.timezone']; // 'UTC'
$locale = $config['app']['locale']; // 'en'
$database = $config['database']; // array
$host = $database['host']; // 'localhost'
```

where `config` directory contains these files:

`app.php`
```php
<?php

return [
    'timezone' => 'UTC',
    'locale' => 'en',
];
```

`database.php`
```php
<?php

return [
    'host' => 'localhost',
    'database' => 'forge',
    'username' => 'forge',
    'password' => '',
];
```