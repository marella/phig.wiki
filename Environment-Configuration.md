If a config filename starts with `.` ([dot files](https://en.wikipedia.org/wiki/Hidden_file_and_hidden_directory#Unix_and_Unix-like_environments)) its values will not have any prefix. Example: `.env.php`. This feature can be used to override values set by normal files. Sensitive information or environment specific configuration can be stored in such files and they can be kept out of source control.

When using a directory path, *dot files* in that directory are not loaded automatically. So they can be specified as optional config.

```php
// specifying it as an optional path will not throw an error if it does not exist
$config = $loader->read(__DIR__.'/config', '.env.php');
$password = $config['database.password']; // 'secret'
```

**Note:** *Dot files* should always return an array of values.

`.env.php`
```php
<?php

return [
    'database.password' => 'secret',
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