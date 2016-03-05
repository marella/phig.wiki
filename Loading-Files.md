Config file paths can be a single file, multiple files or a directory. Trying to load a non-existent file will result in an error.

### Single File

```php
$config = $loader->read('database.php');
$host = $config['database.host'];
```

### Multiple Files

```php
$config = $loader->read(['app.php', 'database.php', 'routes.json']);
$host = $config['database.host'];
```

### Directory

```php
$config = $loader->read(__DIR__.'/config');
$host = $config['database.host'];
```

## Optional Config
Optional config paths can be specified as a second argument. It can be a single file, multiple files or a directory. Optional paths will be loaded only if they exist.

```php
$config = $loader->read(__DIR__.'/config', '.env.php');
$host = $config['database.host'];

$config = $loader->read(__DIR__.'/config', 'non-existent'); // no error
$host = $config['database.host'];
```