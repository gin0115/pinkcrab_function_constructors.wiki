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
___
## similarAsBase() : String -> Bool -> ( String -> Int|Float )
**Lib\Strings**

Returns the similiarlities by defining the CompareWith ($second) in the initial funciton. The returned function then takes the Base ($first) and compares in this order. 

> Uses similar_text($first, $second)

As noted in the PHP docs, a different result can be produced based on order. Please use Str\similarAsComparisson() if you wish to do the check reversed.

```php 
<?php 
/**
 * String -> Bool -> ( String -> Int|Float )
 *
 * @param string $base The stirng to act as the base.
 * @param bool $asPc If set to true will reutrn the percentage match, rather than char count.
 */
function similarAsBase(string $base, bool $asPc = false): callable
    /**
     * @param string $comparissonString The string to compare against base.
     * @return int|float
     */
    return function (string $comparissonString) use ($base, $asPc)

```
Examples.

```php 

$compareTheBaseAsChars = Str\similarAsBase("Apple Tree");
$compareTheBaseAsPC = Str\similarAsBase("Apple Tree", true);
print_r($compareTheBaseAsChars('APPLE BAG')); // 2 (A & Space)
print_r($compareTheBaseAsPC('APPLE BAG')); // 21.052631578947 (2 out of 9.5 in total)

// In the above example we are Apple Tree = 10 Chars & APPLE BAG = 9

// As wiuth similar_text we divide the matches by the avg string length (10 + 9 / 2 = 9.5)
```
___
## similarAsComparisson() : String -> Bool -> ( String -> Int|Float )
**Lib\Strings**

The reverse order of Str\similarAsBase()

```php 
<?php 
/**
 * String -> Bool -> ( String -> Int|Float )
 *
 * @param string $base The stirng to act as the base.
 * @param bool $asPc If set to true will reutrn the percentage match, rather than char count.
 */
function similarAsComparisson(string $base, bool $asPc = false): callable
    /**
     * @param string $comparissonString The string to compare against base.
     * @return int|float
     */
    return function (string $comparissonString) use ($base, $asPc)

```
___
## wordCount() : Int -> String|Null -> ( String -> Int|Array )
**Lib\Strings**

Retruns a callback for counting the number of words in a substring. Custom char list can be passed for customer words.

Acts as a wrapper for str_word_count().

*Constants*
The following constants can be used to set the type.
* WORD_COUNT_NUMBER_OF_WORDS (used as defult)
* WORD_COUNT_ARRAY
* WORD_COUNT_ASSOCIATIVE_ARRAY

```php 
<?php 
/**
 * Int -> String|Null -> ( String -> Int|Array )
 *
 * @param int $format can use WORD_COUNT_NUMBER_OF_WORDS | WORD_COUNT_ARRAY | WORD_COUNT_ASSOCIATIVE_ARRAY
 * @param string|null $charList The char list of option values considered words.
 */
function wordCount(int $format = WORD_COUNT_NUMBER_OF_WORDS, ?string $charList = null): callable
    /**
     * @param string $string The string to pad out.
     * @return int|array
     */
    return function (string $string) use ($format, $charList)

```
Examples.

```php 
// We can build 3 word counters, than can be used in either array filters, or as function.
$basicWordCounter = Str\wordCount(WORD_COUNT_NUMBER_OF_WORDS); 
$wordArray = Str\wordCount(WORD_COUNT_ARRAY);
$wordListPositions = Str\wordCount(WORD_COUNT_ASSOCIATIVE_ARRAY);

// Get the word count for an array of 
$articles = [['title' => 'Something', 'content' => 'blah blah.....'],[......],...];
$wordCounts = array_map(
    F\pipe(F\getProperty('content'), Str\wordCount(WORD_COUNT_NUMBER_OF_WORDS)), 
    $articles
);
// [237, 456, 215, 245, 521];

// Use a regular function
print_r($wordArray('HI BYE MAYBE')); 
// ['HI', 'BYE', 'MAYBE']

print_r($wordListPositions('HI BYE MAYBE')); 
// [0 => 'HI', 3 => 'BYE', 7 => 'MAYBE']

```
