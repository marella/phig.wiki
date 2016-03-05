### has ($key)

Determine if the given configuration value exists.

```php
if ($config->has('app.timezone')) {
    # code...
}

// array access

if (isset($config['app.timezone'])) {
    # code...
}
```

### get ($key, $default = null)

Get the specified configuration value.

```php
$host = $config->get('database.host');
$host = $config->get('database')['host'];
$host = $config->get('database.host', 'localhost'); // default value

// array access

$host = $config['database.host'];
$host = $config['database']['host'];
```

Throws exception when `key` is not set and `default` is null.

```php
$config->get('non-existent'); // error
$config['non-existent']; // error
```

### all

Get all of the configuration items for the application.

```php
$configArray = $config->all();
```