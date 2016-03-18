## Supported File Extensions
- php
- json
- ini
- xml
- yaml or yml (requires [symfony yaml parser](https://symfony.com/doc/current/components/yaml/introduction.html#installation))

> **Note:** `ini` and `xml` parsers only support `string` and `array` values. Other types like `bool`, `null`, `int`, `float` are converted to string values.

|value|ini|xml|
|---|---|---|
|true|'1'|'true'|
|false|''|'false'|
|null|''|'null'|
|1|'1'|'1'|
|2.3|'2.3'|'2.3'|
|yes|'1'|'yes'|
|no|''|'no'|
|on|'1'|'on'|
|off|''|'off'|
|none|''|'none'|

See parser tests for more details.

### getSupportedExtensions ()

Get supported file extensions.

```php
$extensions = $loader->getSupportedExtensions();
```

## Parsers

Parsers are simple classes which can read different file formats using inbuilt PHP functions. File formats are recognized by the file extension. You can use an inbuilt parser for different extensions or create your own. A parser has to implement the `ParserInterface`.

```php
use Phig\Contracts\ParserInterface;

class CustomParser implements ParserInterface
{
    public function parse($path)
    {
        // parse file and return data
    }
}
```

### hasParser ($extension)

Check if a parser exists for a file extension.

```php
if ($loader->hasParser('ext')) {
    # code...
}
```

### getParser ($extension)

Get parser for a file extension.

It resolves the callable that is set using `setParser` method and caches the object.

```php
$parser = $loader->getParser('php');
```

### setParser ($extension, callable $parser)

Set parser for a file extension.

Second parameter is NOT a parser object. It is a `callable` which returns a `ParserInterface` instance. Inbuilt parsers are also registered this way. So a parser object is created only when it is required and the same object will be used for multiple files with same extension.

```php
$loader->setParser('ext', function() {
    return new CustomParser();
});
```

The `ConfigLoader` instance is passed as the first argument to the callable.

For example if you save a PHP file as `config.inc` (not recommended) you can use the inbuilt `PhpParser` for it.
```php
if (!$loader->hasParser('inc')) {
    $loader->setParser('inc', function($loader) {
        return $loader->getParser('php');
    });
}
```