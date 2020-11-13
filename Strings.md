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
___
## tagWrap() : ( string -> string|null ) -> ( string -> string )
**Lib\Strings**

Works pretty much the same wrap() but is more aimed at producing HTML/XML. Opening and Closing are themselve wrapped in <> tags. This allows the easy production of either simple or complex HTML markup.

```php 
<?php 
/**
 * @param string $openingTag
 * @param string|null $closingTag
 * @return callable
 * @annotation : ( string -> string|null ) -> ( string -> string )
 */
function tagWrap(string $openingTag, ?string $closingTag = null): callable
{
    /**
     * @param string $string
     * @return string
     */
    return function (string $string) use ($openingTag, $closingTag): string

$pTag = Str\tagWrap('p');
print_r($pTag('This is a paragraph')); //  <p>This is a paragraph</p>

$divItemTag = Str\tagWrap('div class="item"', 'div');
print_r($divItemTag('DIV')); //  <div class="item">DIV</div>

// Course as with all of these function, we can chain them using pipe or compose.
print_r(
    F\pipe
        ( Str\tagWrap('p')
        , Str\tagWrap('div class="item"', 'div')
        )
    ('Hello World')
);// <div class="item"><p>Hello World</p></div>

```
___
## prepend() : ( string ) -> ( string -> string )
**Lib\Strings**

Prepend lets us define a fixed value, which can then be prepended onto any values we wish.

```php 
<?php 
/**
 * @param string $append
 * @return callable
 * @annotation : ( string ) -> ( string -> string )
 */
function prepend(string $prepend): callable
{
    /**
     * @param string $string
     * @return string
     */
    return function (string $string) use ($prepend): string

$addUnderscores = Str\prepend('__');
print_r($addUnderscores('Name')); // __Name
print_r($addUnderscores('Stuff')); // __Stuff

```