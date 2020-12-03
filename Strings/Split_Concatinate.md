| []()  |   |
|:------:|-------:|
| **Strings : Split & Concatinate** | [Home](wiki/Home) • [Arrays](Arrays) • [Strings](wiki/Strings) • [Numbers](wiki/Numbers) • [Composition](wiki/Composition) • [Comparisons](wiki/Comparisons) • [Function Index](wiki/Index) |

**Strings** \> [Formatting](Formatting) : [Contains & Replace](Contains_Replace) : [Split & Concatinate](Split_Concatinate) : [Sub Strings](Sub_Strings) 
___

___
## prepend() : String -> ( String -> String )
**Lib\Strings**

Prepend lets us define a fixed value, which can then be prepended onto any values we wish.

```php 
<?php 
/**
 * @param string $prepend
 * @return callable
 * @annotation : String -> ( String -> String )
 */
function prepend(string $prepend): callable
{
    /**
     * @param string $string
     * @return string
     */
    return function (string $string) use ($prepend): string
```
Examples.

```php 
// Prepends any string with double underscores.
$addUnderscores = Str\prepend('__');

print_r($addUnderscores('Name')); // __Name
print_r($addUnderscores('Stuff')); // __Stuff

```
___
## append() : String -> ( String -> String )
**Lib\Strings**

Prepend lets us define a fixed value, which can then be prepended onto any values we wish.

```php 
<?php 
/**
 * @param string $append
 * @return callable
 * @annotation : String -> ( String -> String )
 */
function append(string $append): callable
{
    /**
     * @param string $string
     * @return string
     */
    return function (string $string) use ($append): string
```
Examples.

```php 
// Appends any string with double underscores.
$addUnderscores = Str\append('__');

print_r($addUnderscores('Name')); // Name__
print_r($addUnderscores('Stuff')); // Stuff__

```
___
## splitPattern() : String -> ( String -> Array[String]|Null )
**Lib\Strings**

Splits a string into an array of parts based on a predefined pattern. 

```php 
<?php 
/**
 * @param string $pattern
 * @return callable
 * @annotation : String -> ( String -> Array[String]|Null )
 */
function splitPattern(string $pattern): callable
{
    /**
     * @param string $string
     * @return string
     */
    return function (string $string) use ($pattern): string
```
Examples.

```php 
$dateSplitter = Str\splitPattern("/-/");

print_r($dateSplitter("2020-01-01"));
// ['2020','01','01']
print_r($dateSplitter("1987-11-01"));
// ['1987','11','01']

```
___
## split() :  Int -> ( String -> Array[String] )
**Lib\Strings**

Splits a string into an array of sub strings, to a defined length.

Acts as a wrapper for str_split().

```php 
<?php 
/**
 * Int -> ( String -> Array[String] )
 *
 * @param int $length The length to split the sring up with.
 * @return array The parts.
 */
function split(int $length): callable
{
    /**
     * @param string $string The stirng to be split
     * @return string
     */
    return function (string $string) use ($length): array 
```
Examples.

```php 

$splitIntoFours = Str\split(4);
$splitIntoEights = Str\split(8);
$string = 'AAAABBBBCCCCDDDD';

print_r($splitIntoFours($string));
// ['AAAA','BBBB','CCCC','DDDD']

print_r($splitIntoEights($string));
// ['AAAABBBB','CCCCDDDD']

```
