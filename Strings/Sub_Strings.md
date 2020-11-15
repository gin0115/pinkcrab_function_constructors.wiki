# Strings : SubStrings

[Home](../Home) > **[Strings](../Strings)** > [Formatting](Formatting) | [Contains & Replace](Contains_Replace) | [Split & Concatinate](Split_Concatinate) | [Sub Strings](Sub_Strings)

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
     * @param string $string
     * @return int|array
     */
    return function (string $string) use ($format, $charList): int|array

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
    F\pipe(F\getProperty('content'), Str\wordCount()), 
    $articles
);
print_r($wordCounts);
// [237, 456, 215, 245, 521];

// Use a regular function
print_r($wordArray('HI BYE MAYBE')); 
// ['HI', 'BYE', 'MAYBE']

print_r($wordListPositions('HI BYE MAYBE')); 
// [0 => 'HI', 3 => 'BYE', 7 => 'MAYBE']

```
___
## firstPosistion() : String -> Int -> Bool -> ( String -> String|null )
**Lib\Strings**

Creates a function for finding the first instance of a sub string within a string. Both the srtating offset and case sensitivity can be pre defined.

Acts as a wrapper for strpos() and stripos().

*Constants*
The following constants can be used to set if checking for case sensitivity.

* STRINGS_CASE_SENSITIVE (used as defult)
* STRINGS_CASE_INSENSITIVE

```php 
<?php 
/**
* String -> Int -> Bool -> ( String -> String|null )
 *
 * @param string $needle The value to look for.
 * @param int  $offset The offset to start
 * @param int $flags STRINGS_CASE_SENSITIVE | STRINGS_CASE_INSENSITIVE
 * @return callable
 */
function firstPosistion( string $needle, int $offset = 0, int $flags = S TRINGS_CASE_SENSITIVE): callable 
    /**
     * @param string $haystack The haystack to look throuh.
     * @return int|null
     */
    return function (string $haystack) use ($needle, $offset, $caseSensitive): ?int

```
Examples.

```php 

// Find first instance of apple.
$firstApple = Str\firstPosistion('Apple');
print $firstApple('Apples are tasty, I love Apples'); // 0
print $firstApple('I really dont like Apples'); // 19
print $firstApple('APPLES ARE TASTY') // Null as case sensitive.

// Ignore the first 10 chars and any case.
$firstishApple = Str\firstPosistion('ApPle', 10, STRINGS_CASE_INSENSITIVE);
print $firstishApple('Hmm yes, APPLES are really tasty.') // in first 10 chars.
print $firstishApple('I really dont like APplE Trees.'); // 19
```
___
## lastPosistion() : String -> Int -> Bool -> ( String -> String|null )
**Lib\Strings**

Creates a function for finding the last instance of a sub string within a string. Both the srtating offset and case sensitivity can be pre defined.

Acts as a wrapper for strrpos() and strripos().

*Constants*
The following constants can be used to set if checking for case sensitivity.

* STRINGS_CASE_SENSITIVE (used as defult)
* STRINGS_CASE_INSENSITIVE

```php 
<?php 
/**
* String -> Int -> Bool -> ( String -> String|null )
 *
 * @param string $needle The value to look for.
 * @param int  $offset The offset to start
 * @param int $flags STRINGS_CASE_SENSITIVE | STRINGS_CASE_INSENSITIVE
 * @return callable
 */
function lastPosistion( string $needle, int $offset = 0, int $flags = S TRINGS_CASE_SENSITIVE): callable 
    /**
     * @param string $haystack The haystack to look throuh.
     * @return int|null
     */
    return function (string $haystack) use ($needle, $offset, $caseSensitive): ?int

```
___
## firstSubString() : String -> Int -> ( String -> String|null )
**Lib\Strings**

Searchs for a pre defined substring and returns all the prceeding text. 
The direction and case sensitivity can be set with flags.

When being called before needle, will omit the passed value. If afterwards, will include it.

Acts as a wrapper for strpos() and stripos().

*Constants*
The following constants can be used to set if checking for case sensitivity.

* STRINGS_CASE_SENSITIVE (used as defult)
* STRINGS_CASE_INSENSITIVE
* STRINGS_AFTER_NEEDLE (used as defult)
* STRINGS_BEFORE_NEEDLE

```php 
<?php 
/**
 * String -> Int -> ( String -> String|null )
 *
 * @param string $needle The substring to look for.
 * @param int $flags Possible STRINGS_CASE_INSENSITIVE | STRINGS_CASE_SENSITIVE | STRINGS_AFTER_NEEDLE | STRINGS_BEFORE_NEEDLE
 * @return callable
 */
function firstSubString(
    string $needle,
    int $flags = STRINGS_CASE_SENSITIVE | STRINGS_AFTER_NEEDLE
): callable {
    /**
     * @param string $haystack The haystack to look through.
     * @return int|null
     */
    return function (string $haystack) use ($needle, $beforeNeedle, $caseSensitive): ?string

```
Examples.

```php 

// Get all after hij, case senstive.
$caseSenseAfter = Str\firstSubString('hij');

print_r($caseSenseAfter('abdchishfhhijkl')); // hijkl
print_r($caseSenseAfter('abcderghiJklmn')); // null

// Same again but without the case constraint.
$caseInsenseAfter = Str\firstSubString('hij', STRINGS_CASE_INSENSITIVE);

print_r($caseSenseAfter('abdchishfhhijkl')); // hijkl
print_r($caseSenseAfter('abcderghiJklmn')); // hiJklmn

// Searching all before
$caseInsenseBefore = Str\firstSubString('hij', STRINGS_BEFORE_NEEDLE | STRINGS_CASE_INSENSITIVE);

print_r($caseInsenseBefore('abdchishfhhijkl')); // abdchishfh
print_r($caseInsenseBefore('abcderghiJklmn')); // abcderg
```

___
## firstChar() : String -> ( String -> String|null )
**Lib\Strings**

Returns a function for finding the first occurance of a character, from pre defined mask. Will return the remainder of the string once it finds any. 

Acts as a wrapper for strpbrk().


```php 
<?php 
/**
 * String -> ( String -> String|null )
 *
 * @param string $chars All characters to check with.
 * @return callable
 */
function firstChar(string $chars): callable
{
    /**
     * @param string $haystack
     * @return string|null
     */
    return function (string $haystack) use ($chars): ?string

```
Examples.

```php 

// Find the first a or b
$firstAorB = Str\firstChar('ab');

print_r($firstAorB('WETRYITabNM,JKLFSD')); // abNM,JKLFSD
print_r($firstAorB('OIUWETXVCNM')); // null

```

___
## lastChar() : String -> ( String -> String|null )
**Lib\Strings**

Returns a function for finding the first occurance of the character passed. Unline firstChar(), this can only search for a single character, any others passed will be ignored.

Acts as a wrapper for strpbrk().


```php 
<?php 
/**
 * String -> ( String -> String|null )
 *
 * @param string $chars character to find
 * @return callable
 */
function lastChar(string $chars): callable
{
    /**
     * @param string $haystack
     * @return string|null
     */
    return function (string $haystack) use ($chars): ?string

```
Examples.

```php 
// Find the last a
$lastA = Str\lastChar('ab'); // b will be ignored

print_r($lastA('b4a1a2a3a4a5a6')); // a6
print_r($lastA('ebaruaweyriwyariwa1b2345abc')); // abc

```

___
## translateWith() : Array[String] -> ( String -> String )
**Lib\Strings**

Pass in an array of values to create a translator that can be used on single strings, or used with array map, to translate an array of string.

Dictionary values should be passed as **'from => 'to**
['coke' => 'pepsi']

Acts as a wrapper for strtr().


```php 
<?php 
/**
 * Array[String] -> ( String -> String )
 *
 * @param array $dictionary
 * @return callable
 */
function translateWith(array $dictionary): callable
{
    /**
     * @param string $haystack
     * @return string|null
     */
    return function (string $haystack) use ($dictionary): ?string

```
Examples.

```php 
// Replace that_brand with the_brand_that_pays
$censorship = Str\lastChar(['that_brand' => 'the_brand_that_pays']); 

print_r($censorship('that_brands new item is great....')); // the_brand_that_pays new item is great
```