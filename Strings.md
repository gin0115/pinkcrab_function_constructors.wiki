# Strings

A selection of functions for working with strings.
___
## wrap() : ( string -> string|null ) -> ( string -> string )
**Lib\Strings**

Wraps a string in either the same value either side or with different strings. Can be used to add quotes or wrap in none html tags (markdown etc)

```php 
<?php 
/**
 * @param string $opening
 * @param string|null $closing
 * @return callable
 * @annotation : ( string -> string|null ) -> ( string -> string )
 */
function wrap(string $opening, ?string $closing = null): callable
{
    /**
     * @param string $string
     * @return string
     */
    return function (string $string) use ($opening, $closing): string

// Wrap same on both ends
$wrapInQuotes = Str\wrap('"');
print_r($wrapInQuotes('HI')); //  "HI"

// Wrap differently front and back.
$wrapInRandomness = Str\wrap('dgsdgsdgsdgs', 'ieuytioweutrioweut');
print_r($wrapInRandomness('HI')); //  dgsdgsdgsdgsHIieuytioweutrioweut

```