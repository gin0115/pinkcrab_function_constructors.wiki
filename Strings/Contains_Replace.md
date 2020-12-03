| []()  |   |
|:------:|-------:|
| **Strings : Contains & Replace** | [Home](wiki/Home) • [Arrays](Arrays) • [Strings](wiki/Strings) • [Numbers](wiki/Numbers) • [Composition](wiki/Composition) • [Comparisons](wiki/Comparisons) • [Function Index](wiki/Index) |

**Strings** \> [Formatting](Formatting) : [Contains & Replace](Contains_Replace) : [Split & Concatinate](Split_Concatinate) : [Sub Strings](Sub_Strings) 
___
## findToReplace() : string -> ( string ) -> ( string -> string )
**Lib\Strings**

Most of the partial application functions we have are only 2 steps, but this requires 3. This more verbose findToReplace function allows the values to be dynamically generated at different parts of an execution, by passing the partially resolved function around.

```php 
<?php 
/**
 * String -> ( String ) -> ( String -> String )
 *
 * @param stirng  $find Value to look for
 * @return callable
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
```
Example
```php 
<?php 

$findMyName = Str\findToReplace('My Name');
$redactMyName = $findMyName('Redacted Name');

$string = "My Name was doing something and then My Name did something else.";
$redactedString = $redactMyName($string);
// "Redacted Name was doing something and then Redacted Name did something else."
```
___
## replaceWith() : string -> string -> ( string -> stirng )
**Lib\Strings**

A simpler version of findToReplace, where we set the find and replace value upfront. 

```php 
<?php 
/**
 * String -> String -> ( String -> Stirng )
 *
 * @param stirng  $find
 * @param stirng  $replace
 * @return callable
 */
function replaceWith(string $find, string $replace): callable
    /**
     * @param string $source
     * @return string
     */
    return function ($source) use ($find, $replace): string
```
Example
```php 
<?php 

$redactMyName = Str\replaceWith('My Name', '__Redacted_Name__');

$string = "My Name was doing something and then My Name did something else.";
$redactedString = $redactMyName($string);
// "__Redacted_Name__ was doing something and then __Redacted_Name__ did something else."

```

___
## startsWith() : string -> ( string -> bool )
**Lib\Strings**

Checks if a string starts with a defined sub string.

```php 
<?php 
/**
 * String -> ( String -> Bool )
 *
 * @param string $find The value to look for.
 * @return callable
 */
function startsWith(string $find): callable
    /**
     * @param string $source
     * @return bool
     */
    return function (string $source) use ($find): bool
```
Example
```php 
<?php 

// Find all accounts starting with AB.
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
___
## endsWith() : string -> ( string -> bool )
**Lib\Strings**

Checks if a string ends with a defined sub string.

```php 
<?php 
/**
 * String -> ( String -> Bool )
 *
 * @param string $find The value to look for.
 * @return callable
 */
function endsWith(string $find): callable
    /**
     * @param string $source
     * @return bool
     */
    return function (string $source) use ($find): bool
```
Example
```php 
<?php 
// All accounts ending in AB
$accountAB = Str\endsWith('AB');

print_r($accountAB('1243423AB')); // TRUE
print_r($accountAB('G767668AB')); // TRUE
print_r($accountAB('B453453AD')); // FALSE
```
___
## contains() : string -> ( string -> bool )
**Lib\Strings**

Checks if a string contains a substring.

```php 
<?php 
/**
 * String -> ( String -> bool )
 *
 * @param string $needle The value to look for.
 * @return callable
 */
function contains(string $needle): callable
{
    /**
     * @param string $haystack String to look in.
     * @return bool
     */
    return function (string $haystack) use ($needle): bool
```
Example
```php 
<?php 

$accountRT = Str\contains('RT');

print_r($accountRT('1RT243423')); // TRUE
print_r($accountRT('G76RT7668')); // TRUE
print_r($accountRT('B45AD3453')); // FALSE

```

___
## containsPattern() : string -> ( string -> bool )
**Lib\Strings**

This lets us pass in a regrex expression to find if the string contains anything that matches.

Uses preg_match() under the hood, but only passes in pattern and source.

```php 
<?php 
/**
 * String -> ( String -> bool )
 *
 * @param string $pattern
 * @return void
 */
function containsPattern(string $pattern): callable
{
    /**
     * @param string $source String to look in.
     * @return bool
     */
    return function (string $source) use ($pattern): bool
```
Example.

In this example we are looking for any string which contains foo, but doesnt have a bar before it.
```php 
<?php 

$hasFooWithoutPreceedingBar = Str\containsPattern('/(?!.*bar)(?=.*foo)^(\w+)$/');

$hasFooWithoutPreceedingBar('blahfooblah'); // TRUE
$hasFooWithoutPreceedingBar('somethingfoo'); // TRUE
$hasFooWithoutPreceedingBar('blahfooblahbarfail'); //FALSE
$hasFooWithoutPreceedingBar('shouldbarfooshouldfail'); //FALSE
$hasFooWithoutPreceedingBar('barfoofail'); //FALSE

```