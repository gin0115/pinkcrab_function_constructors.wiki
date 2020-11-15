# Strings : SubStrings

**Strings** > [Formatting](Formatting) | [Contains & Replace](Contains_Replace) | [Split & Concatinate](Split_Concatinate) | [Sub Strings](Sub_Strings)

___
## replaceSubString() : String -> Int -> Int|Null -> ( String -> String )
**Lib\Strings**

Replaces a substring and all following text if required. Uses **substr_replace()** under the hood.

Passing a value of 0 to the length, will stop at the end of the subsstring inserted.

```php 
<?php 
/**
 * String -> Int -> Int|Null -> ( String -> String )
 *
 * @param string $replace The value to replace in passed string
 * @param int $offset The offset to start, negative numbers count back from end.
 * @param int|null $length Numer of chars to stop replacing at end of replacement.
 */
function replaceSubString(
    string $replace,
    int $offset = 0,
    ?int $length = null
): callable {
    /**
     * @param string $string
     * @return string
     */
    return function (string $string) use ($replace, $offset, $length): string

```
Examples.

```php 

$atStart = Str\replaceSubString('PHP');
$startAt10 = Str\replaceSubString('PHP', 10);
$startAt10For5 = Str\replaceSubString('PHP', 10, 5);

$string = "abcdefghijklmnopqrstuvwxyz";

print $atStart($string) // 'PHP'
print $startAt10($string) // 'abcdefghijPHP'
print $startAt10For5($string) // 'abcdefghijPHPpqrstuvwxyz'

```
___
## countChars() : Int -> ( String -> Array|String )
**Lib\Strings**

Counts the number of chars in a defined string. Uses count_chars under the hood and accepts all modes.

```php 
<?php 
/**
 * Int -> ( String -> Array|String )
 *
 * @link https://www.php.net/manual/en/function.count-chars.php
 * @param int $mode See the PHP docs for details.
 * @return callable
 */
function countChars(?int $mode = null): callable
{
    /**
     * @param string $string The string to have its char counted.
     * @return array
     */
    return function (string $string) use ($mode)

```
Examples.

```php 

$allByteCodes = Str\countChars(1);
print_r($allByteCodes('Hello'));
// [ 72 => 1, 101 => 1, 108 => 2, 111 => 1]


// Get encoded char count.
$decodedCharCount = F\pipe(
    Str\countChars(1),
    Arr\mapKey('chr')
);

print_r($decodedCharCount('Hello'));
// [ H => 1, e => 1, l => 2, o => 1 ]
```
___
## countSubString() : Int -> ( String -> Array|String )
**Lib\Strings**

Counts the occurances of a defined sub string in any string. Makes use of substr_count and gives access to both offset and length. 

```php 
<?php 
/**
 * String -> Int -> Int|Null -> ( String -> Int )
 *
 * @param string $needle The subsring to find
 * @param int $offset Place to start, defaults to 0 (start)
 * @param int|null $length Max length after offset to search.
 */
function countSubString(
    string $needle,
    int $offset = 0,
    ?int $length = null
): callable {
    /**
     * @param string $haystack
     * @return int|array
     */
    return function (string $haystack) use ($needle, $offset, $length): int

```
Examples.

```php 

$findingNemoAll = Str\countSubString('Nemo');
$findingNemoFrom10 = Str\countSubString('Nemo', 10);
$findingNemoFrom10For10 = Str\countSubString('Nemo', 10, 10);

$nemos = 'Nemo Nemo Nemo Nemo Nemo ' // 25 Chars
print_r($findingNemoAll($nemos)); // 5
print_r($findingNemoFrom10($nemos)); // 3
print_r($findingNemoFrom10For10($nemos)); // 2
```