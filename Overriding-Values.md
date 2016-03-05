Files are loaded in the order they are specified. If two files lead to same config value then the second file value will override the first one.

**Warning:** When a directory path is given files are loaded in alphabetical order. To avoid confusion specify each path separately.

```php
$config = $loader->read(['database.php', 'database.host.php']);
$host = $config['database.host']; // '127.0.0.1'

$config = $loader->read(['database.host.php', 'database.php']);
$host = $config['database.host']; // 'localhost'
```

**ProTip:** This feature works best with *dot files*. See [[Environment Configuration]].

`database.host.php`
```php
<?php

return '127.0.0.1';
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