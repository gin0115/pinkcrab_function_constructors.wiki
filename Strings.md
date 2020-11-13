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
## asUrl() : ( string -> string|null ) -> ( string -> string )
**Lib\Strings**

Very similar to how tagWrap works, but set more for creating <a> links.

```php 
<?php 
/**
 * @param string $url
 * @param string|null $target
 * @return callable
 * @annotation : ( string -> string|null ) -> ( string -> string )
 */
function asUrl(string $url, ?string $target = null): callable
{
    /**
     * @param string $string
     * @return string
     */
    return function (string $string) use ($url, $target): string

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
## prepend() : ( string ) -> ( string -> string )
**Lib\Strings**

Prepend lets us define a fixed value, which can then be prepended onto any values we wish.

```php 
<?php 
/**
 * @param string $prepend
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

___
## append() : ( string ) -> ( string -> string )
**Lib\Strings**

Prepend lets us define a fixed value, which can then be prepended onto any values we wish.

```php 
<?php 
/**
 * @param string $append
 * @return callable
 * @annotation : ( string ) -> ( string -> string )
 */
function append(string $append): callable
{
    /**
     * @param string $string
     * @return string
     */
    return function (string $string) use ($append): string

$addUnderscores = Str\append('__');
print_r($addUnderscores('Name')); // Name__
print_r($addUnderscores('Stuff')); // Stuff__

```
___
## findToReplace() : ( string ) -> ( string ) -> ( string -> stirng )
**Lib\Strings**

Most of the partial application functions we have are only 2 steps, but this requires 3. This more verbose findToReplace function allows the values to be dynamically generated at different parts of an execution, by passing the partially resolved function around.

```php 
<?php 
/**
 * @param stirng  $find Value to look for
 * @return callable
 * @annotation : ( string ) -> ( string ) -> ( string -> stirng )
 */
function findToReplace(string $find): callable
    /**
     * @param string $replace value to replace with
     * @return callable
     */
    return function (string $replace) use ($find): callable
        /**
         * @param string $subject String to carry out find and replace.
         * @return string
         */
        return function ($subject) use ($find, $replace): string

// Example
$findMyName = Str\findToReplace('My Name');

$redactMyName = $findMyName('Redacted Name');

$string = "My Name was doing something and then My Name did something else.";
$redactedString = $redactMyName($string);
// "Redacted Name was doing something and then Redacted Name did something else."

```
___
## replaceWith() : ( string -> string ) -> ( string -> stirng )
**Lib\Strings**

A simpler version of findToReplace, where we set the find and replace value upfront. 

```php 
<?php 
/**
 * @param stirng  $find
 * @param stirng  $replace
 * @return callable
 * @annotation : ( string -> string ) -> ( string -> stirng )
 */
function replaceWith(string $find, string $replace): callable
{
    /**
     * @param string $source
     * @return string
     */
    return function ($source) use ($find, $replace): string

// Example
$redactMyName = Str\replaceWith('My Name', '__Redacted_Name__');

$string = "My Name was doing something and then My Name did something else.";
$redactedString = $redactMyName($string);
// "__Redacted_Name__ was doing something and then __Redacted_Name__ did something else."

```

___
## startsWith() : ( string ) -> ( string -> bool )
**Lib\Strings**

Checks if a string starts with a defined sub string.

```php 
<?php 
/**
 * @param string $find The value to look for.
 * @return callable
 * @annotation : ( string ) -> ( string -> bool )
 */
function startsWith(string $find): callable
{
    /**
     * @param string $source
     * @return bool
     */
    return function (string $source) use ($find): bool

// Example
$accountAB = Str\startsWith('AB');

print_r($accountAB('AB1243423')); // TRUE
print_r($accountAB('ABG767668')); // TRUE
print_r($accountAB('ADB453453')); // FALSE

// We can make this more flexible using the C\anyTrue() function from the Comparissons libray.

$accountAB_CD_RF = C\anyTrue(
    Str\startsWith('AB'),
    Str\startsWith('CD'),
    Str\startsWith('RF')
);
print_r($accountAB_CD_RF('AB1243423')); // TRUE
print_r($accountAB_CD_RF('CD1243423')); // TRUE
print_r($accountAB_CD_RF('DR1243423')); // FALSE
print_r($accountAB_CD_RF('RF1243423')); // TRUE

```