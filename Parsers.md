Parsers are simple classes which can read different file formats using inbuilt PHP functions. File formats are recognized by the file extension.

### Supported File Extensions
- [php](/tests/data/parsers/a.php)
- [json](/tests/data/parsers/a.json)
- [ini](/tests/data/parsers/a.ini)
- [xml](/tests/data/parsers/a.xml)
- [yaml](/tests/data/parsers/a.yaml) or [yml](/tests/data/parsers/a.yml) (requires [symfony yaml parser](https://symfony.com/doc/current/components/yaml/introduction.html#installation))

### Custom Parsers

A parser has to implement the `ParserInterface`. You can use an inbuilt parser for different extensions or create your own.

```php
use Phig\Contracts\ParserInterface;

class CustomParser implements ParserInterface
{
    public function parse($path)
    {
        // parse the file and return the output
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