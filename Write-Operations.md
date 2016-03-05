`ConfigLoader`'s `read` method returns a read-only config object. To get a writable config object use `load` method.

```php
$loader = new \Phig\ConfigLoader();
$config = $loader->load(__DIR__.'/config');
```

**Note:** Changes made to the config object will NOT be reflected back to the source files.

### set ($key, $value = null)

Set a given configuration value.

```php
$config->set('app.timezone', 'UTC');
$config->set(['app.locale' => 'en']);
$config->set([
    'app.timezone' => 'UTC',
    'app.locale' => 'en',
]);

// array access

$config['app.timezone'] = 'UTC';
```

Config can not be set this way:
```php
$config['app']['timezone'] = 'UTC'; // ERROR
```