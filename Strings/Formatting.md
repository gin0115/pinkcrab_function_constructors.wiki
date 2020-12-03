| []()  |   |
|:------:|-------:|
| **Strings : Formatting** | [Home](wiki/Home) • [Arrays](Arrays) • [Strings](wiki/Strings) • [Numbers](wiki/Numbers) • [Composition](wiki/Composition) • [Comparisons](wiki/Comparisons) • [Function Index](wiki/Index) |

**Strings** \> [Formatting](Formatting) : [Contains & Replace](Contains_Replace) : [Split & Concatinate](Split_Concatinate) : [Sub Strings](Sub_Strings) 
___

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
foreach($links as $link)    // By using the 2nd parameter, we can set links to open in a new window (or any other target)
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
## addSlashes() :  String -> ( String -> String )
**Lib\Strings**

Adds C style slashes to a string based on defined pattern of charactres.

Acts as a wrapper for addcslashes().

```php 
<?php 
/**
 * String -> ( String -> String )
 *
 * @param string $charList The Char list to add slashes too.
 * @return callable
 */
function addSlashes(string $charList): callable
    /**
     * @param string $string The stirng to have char, slash escaped.
     * @return string
     */
    return function (string $string) use ($charList): string 
```
Examples.

```php 

$addSlashesA = Str\addSlashes('a');
$addSlashesAD = Str\addSlashes('ad');

$addSlashesA('happy days'); // 'h\appy d\ays'
$addSlashesAD('happy days'); // 'h\appy \d\ays'
```
___
## chunk() :  Int -> String -> ( String -> String )
**Lib\Strings**

Splits up a string based on fixed length and defined line end. 

Acts as a wrapper for chunk_split().

```php 
<?php 
/**
 * Int -> String -> ( String -> String )
 *
 * @param init $length The legenth of each chunk.
 * @param string $end The string to use at the end.
 * @return callable
 */
function chunk(int $length, string $end = "\r\n"): callable
    /**
     * @param string $string The stirng to be chunked
     * @return string
     */
    return function (string $string) use ($length, $end): string
```
Examples.

```php 

$splitIntoFours = Str\chunk(4, '-');
$splitIntoSevens = Str\chunk(7, '__');
$string = 'aaaaabbbbbccccc';

print_r($splitIntoFours($string));
// aaaaa-bbbbb-ccccc-

print_r($splitIntoSevens($string));
// aaaaabb__bbbcccc__c__

```

___
## wordWrap() :  Int -> String -> Bool -> ( String -> String )
**Lib\Strings**

Splits strings to a defined legnth, with a set line ending but also allows words to not be broken up.

Acts as a wrapper for word_wrap().

```php 
<?php 
/**
 * Int -> String -> Bool -> ( String -> String )
 *
 * @param int $width Max width for each "line"
 * @param string $break The stirng to use to denote the end of line.
 * @param bool $cut If set to true, words are cut at $width, else overflow.
 * @return callable
 */
function wordWrap(int $width, string $break = "\n", bool $cut = false): callable
    /**
     * @param string $string The stirng to be wrapped
     * @return string
     */
    return function (string $string) use ($width, $break, $cut): string
```
Examples.

```php 

$loose10 = Str\wordWrap(10, '--');
$tight5 = Str\wordWrap(5, '--', true);

// With no spaces.
$string = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
$loose10($string);
// 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'
$tight5($string)
// 'ABCDE--FGHIJ--KLMNO--PQRST--UVWXY--Z'

// With spaces.
$string = "ABCDEF GHIJK LMN OPQ RST UV WX YZ";
$loose10($string);
// 'ABCDEF--GHIJK LMN--OPQ RST UV--WX YZ'
$tight5($string);
// 'ABCDE--F--GHIJK--LMN--OPQ--RST--UV WX--YZ'
```


___
## trim() :  String -> ( String -> String )
**Lib\Strings**

Trims chars defined in the map from either end of a string.

Acts as a wrapper for trim().

```php 
<?php 
/**
 * String -> ( String -> String )
 *
 * @param string $mask
 * @return callable
 */
function trim(string $mask = "\t\n\r\0\x0B"): callable
    /**
     * @param string $string The string to be trimmed
     * @return array
     */
    return function (string $string) use ($mask): string
```
Examples.

```php 

$trimUnderscores = Str\trim("_");

print $trimUnderscores('_______HELLO_________'); // HELLO

```

___
## lTrim() :  String -> ( String -> String )
**Lib\Strings**

Trims chars defined in the map from the left of a string.

Acts as a wrapper for ltrim().

```php 
<?php 
/**
 * String -> ( String -> String )
 *
 * @param string $mask
 * @return callable
 */
function lTrim(string $mask = "\t\n\r\0\x0B"): callable
    /**
     * @param string $string The string to be trimmed
     * @return array
     */
    return function (string $string) use ($mask): string
```
Examples.

```php 

$trimUnderscores = Str\lTrim("_");

print $trimUnderscores('_______HELLO_________'); // HELLO_________

```
___
## rTrim() :  String -> ( String -> String )
**Lib\Strings**

Trims chars defined in the map from the left of a string.

Acts as a wrapper for rtrim().

```php 
<?php 
/**
 * String -> ( String -> String )
 *
 * @param string $mask
 * @return callable
 */
function rTrim(string $mask = "\t\n\r\0\x0B"): callable
    /**
     * @param string $string The string to be trimmed
     * @return array
     */
    return function (string $string) use ($mask): string
```
Examples.

```php 

$trimUnderscores = Str\rTrim("_");

print $trimUnderscores('_______HELLO_________'); // _________HELLO
```

___
## pad() : Int -> String -> Int -> ( String -> String )
**Lib\Strings**

Pads a string to predefined length, with a filler and defined direction.

Acts as a wrapper for str_pad().

*Constants*
The following constants can be used to set the type.
* STR_PAD_RIGHT (used as defult)
* STR_PAD_LEFT
* STR_PAD_BOTH

```php 
<?php 
/**
 * Int -> Stirng -> Int -> ( String -> String )
 *
 * @param int $length Max length to make string.
 * @param string $padContent The value to padd the stirng with (defulats to ' ')
 * @param int $type How to pad, please use these constants. STR_PAD_RIGHT|STR_PAD_LEFT|STR_PAD_BOTH
 */
function pad(int $length, string $padContent = ' ', int $type = STR_PAD_RIGHT): callable
    /**
     * @param string $string The string to pad out.
     * @return string
     */
    return function (string $string) use ($length, $padContent, $type): string
```
Examples.

```php 

$left = Str\pad(10, '.', STR_PAD_LEFT);
$both = Str\pad(10, '^', STR_PAD_BOTH);
$right = Str\pad(10, '_', STR_PAD_RIGHT); // Right is defaut, so can use. Str\pad(10, '_')

print $left('HI'); // ........HI
print $both('HI'); // ^^^^HI^^^^
print $right('HI'); // HI________
```

___
## repeat() : Int -> ( String -> String )
**Lib\Strings**

Creates a string repeater that can be pre defined with a count to repeat for.

Acts as a wrapper for str_repeat().

```php 
<?php 
/**
* Int -> ( String -> String )
 *
 * @param int $count Number of times to repeat string.
 * @return callable
 */
function repeat(int $count): callable
    /**
     * @param string $string The string to repeat
     * @return int|float
     */
    return function (string $string) use ($count)
```
Examples.

```php 

$wet = Str\repeat(2);
$notDry = Str\repeat(4);

print $wet('echo "Hello world!"'); // Hello world!Hello world!
print $notDry('BUT PHP IS MINT '); // BUT PHP IS MINT BUT PHP IS MINT BUT PHP IS MINT BUT PHP IS MINT 
```

___
## stripTags() : String|Null -> ( String -> String )
**Lib\Strings**

Allows for the preloading of stripTags with allowed tags and then used to strip tags from string.

Acts as a wrapper for strip_tags().

```php 
<?php 
/**
 * String|Null -> ( String -> String )
 *
 * @param string|null $allowedTags The allowed tags, pass null or leave blank for none.
 * @return callable
 */
function stripTags(?string $allowedTags = null): callable
{
    /**
     * @param string $string The string to strip tags from.
     * @return string
     */
    return function (string $string) use ($allowedTags): string
```
Examples.

```php 

// Remove all except P & Div tags.
$potentialHTMLStrings = ['<div>Divs in divs as far as the eye could see</div>', '<p>Oh no an image<img src=".."></p>'...];

// Passed into array map, will 
$removedImages = array_map(Str\stripTags('<p><div>'), $potentialHTMLStrings);
print_r($removedImages);
// ['<div>Divs in divs as far as the eye could see</div>', '<p>Oh no an image</p>'...]
```