# Strings : Formatting

**Strings** > [Formatting](Formatting) | [Contains & Replace](Contains_Replace) | [Split & Concatinate](Split_Concatinate) | [Sub Strings](Sub_Strings)

A selection of functions for working with strings.
___
## wrap() : string -> string|null -> ( string -> string )
**Lib\Strings**

Wraps a string in either the same value either side or with different strings. Can be used to add quotes or wrap in none html tags (markdown etc)

```php 
<?php 
/**
 * String -> String|Null -> ( String -> String )
 *
 * @param string $opening
 * @param string|null $closing
 * @return callable
 */
function wrap(string $opening, ?string $closing = null): callable
{
    /**
     * @param string $string
     * @return string
     */
    return function (string $string) use ($opening, $closing): string
```
Examples.

```php 
// Wrap same on both ends
$wrapInQuotes = Str\wrap('"');
print_r($wrapInQuotes('HI')); //  "HI"

// Wrap differently front and back.
$wrapInRandomness = Str\wrap('dgsdgsdgsdgs', 'ieuytioweutrioweut');
print_r($wrapInRandomness('HI')); //  dgsdgsdgsdgsHIieuytioweutrioweut

```
___
## tagWrap() : string -> string|null -> ( string -> string )
**Lib\Strings**

Works pretty much the same wrap() but is more aimed at producing HTML/XML. Opening and Closing are themselve wrapped in <> tags. This allows the easy production of either simple or complex HTML markup.

```php 
<?php 
/**
 *
 *  string -> string|null -> ( string -> string )
 *
 * @param string $openingTag
 * @param string|null $closingTag
 * @return callable
 */
function tagWrap(string $openingTag, ?string $closingTag = null): callable
{
    /**
     * @param string $string
     * @return string
     */
    return function (string $string) use ($openingTag, $closingTag): string
```
Examples.

```php 

// Wrap a string as a P tag.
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
## asUrl() : string -> string|null -> ( string -> string )
**Lib\Strings**

Very similar to how tagWrap works, but set more for creating <a> links.

```php 
<?php 
/**
 * 
 * String -> String|Null -> ( String -> String )
 *
 * @param string $url
 * @param string|null $target
 * @return callable
 */
function asUrl(string $url, ?string $target = null): callable
{
    /**
     * @param string $string
     * @return string
     */
    return function (string $string) use ($url, $target): string
```
Examples.

```php 
$allTheSameLink = Str\asUrl('https://url.tld');
print($allTheSameLink('Home')); // <a href='https://url.tld'>Home</a>
print($allTheSameLink('Contact')); // <a href='https://url.tld'>Contact</a>

// If you wanted to use this more dynamically.
$links = [
    ['url' => 'www.ww.w', 'text' => 'Alpha'],
    ['url' => 'www.ww.d', 'text' => 'Bravo'],
];
foreach($links as $link){
    // By using the 2nd parameter, we can set links to open in a new window (or any other target)
    print( 
        Str\asUrl( $link['url'], '_blank' )( $link['text'] ) 
    );
}
// <a href='www.ww.w' target='_blank'>Alpha</a> <a href='www.ww.d' target='_blank'>Bravo</a>

```
*If you need to add more attributes to the link, please consider using the tagWrap function*

___
## vSprintf() : Array[String] -> ( String -> String )
**Lib\Strings**

Wrapper for vSprintf, pass in an array of values to be replaced and the returning fucntion will format any string passed in with the matching placeholders.

```php 
<?php 
/**
 * Array[String] -> ( String -> String )
 *
 * @param array $args
 * @return callable
 */
function vSprintf(array $args = []): callable
{
    /**
     * @param string $string
     * @return string Will return orginial string if false.
     */
    return function (string $string) use ($args): ?string
```
Examples.

```php 

$usualRecall = "Dear customer, we are sorry but %s has been recalled. Please email %s for details on returning the item by %s......blah";

$thisRecallFormatter = Str\vSprintf(['Sega Dishwasher FG234-A', 'returns@index.co.uk', 'Last Sunday, whoops, sorry']);

print $thisRecallFormatter($usualRecall);
```
> Dear customer, we are sorry but Sega Dishwasher FG234-A has been recalled. Please email returns@index.co.uk for details on returning the item by Last Sunday, whoops, sorry......blah

___
## decimialNumber() : Int -> String -> String -> ( String|Int|Float -> String )
**Lib\Strings**

Creates a formatter for turning a numerical value into a formatted string. Acts as a wrapper for number_format().

```php 
<?php 
/**
 * Int -> String -> String -> ( String|Int|Float -> String )
 *
 * @param string $precission Number of decimal places
 * @param string $point The deciaml seperator
 * @param string $thousands The thousand seperator.
 * @return callable
 */
function decimialNumber(int $precission = 2, $point = '.', $thousands = ''): callable
{
    /**
     * @param string|int|float $number
     * @return string
     */
    return function ($number) use ($precission, $point, $thousands): string
```
Examples.

```php 

$eightDecimalPlaces = Str\decimialNumber(8);
$tenDecimalPlaces = Str\decimialNumber(10);
$doubleDecimalPlaces = Str\decimialNumber(10);

print_r($eightDecimalPlaces(3.5)); "3.5000000"
print_r($eightDecimalPlaces("2.658")); "2.6580000000"
print_r($doubleDecimalPlaces(M_PI)); "3.14"

// You can set the deciamal and thousands delimiter too.
$withPipe = Str\decimialNumber(2, '.', '|');
print $withPipe(123456789.123456); //'123|456|789.12'
```

