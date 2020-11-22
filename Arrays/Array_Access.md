| []()  |   |
|:------:|-------:|
| **Arrays : Access** | [Home](../Home) • [Arrays](../Arrays) • [Strings](../Strings) • [Numbers](../Numbers) • [Composition](../Composition) • [Comparisons](../Comparisons) • [Function Index](../Index) |

**Arrays** \> [Access](Array_Access) : [Filter & Map](Array_Filter_Map) : [Operations](Array_Operations)
___

A selection of general functions for working with arrays.
___
## pushHead() : Array[A] -> ( B -> Array[B,A] )
**Lib\Arrays**

Pushes an item to the head(start) of an array.

```php 
<?php 
/**
 *  Array[A] -> ( B -> Array[B,A] )
 *
 * @param array $array
 * @return callable
 * @annotaion: 
 */
function pushHead(array $array): callable
{
    /**
     * @param mixed $value Adds value end of an array.
     * @return array New array with value on tail.
     */
    return function ($value) use ($array): array

```
Example.

```php 
<?php
$nums = [2,3,4,5,6];

// This can either be used via currying.
$nums = Arr\pushHead($nums)(1);
print_r($nums); //  [1,2,3,4,5,6]

// Or as a custom function.
$addToMe = Arr\pushHead($nums);
print_r( $addToMe(0) ); //  [0,1,2,3,4,5,6]

```
___
## pushTail() : array[a] -> ( b -> array[a,b] )
**Lib\Arrays**

Pushes an item to the tail(end) of an array.

```php 
<?php 
/** 
 *  Array[A] -> ( B -> Array[B,A] )
 *
 * @param array $array
 * @return callable
 */
function pushTail(array $array): callable
    /**
     * @param mixed $value Adds value start of array.
     * @return array New array with value on head.
     */
    return function ($value) use ($array): array

```
Example.

```php 
<?php
$nums = [2,3,4,5,6];

// This can either be used via currying.
$nums = Arr\pushTail($nums)(7);
print_r($nums); //  [2,3,4,5,6,7]

// Or as a custom function.
$addToMe = Arr\pushTail($nums);
print_r( $addToMe(8) ); //  [2,3,4,5,6,7,8]

```
___
## head() : array[a,b] -> a|null
**Lib\Arrays**

Takes the first value from an array, doesnt alter the intial array.

```php 
<?php 
/**
 * @param array $array The array.
 * @return mixed Will return the first value is array is not empty, else null.
 * @annotaion: array -> a
 */
function head(array $array): mixed

```
Example.

```php 
<?php
$nums = [2,3,4,5,6];
print_r( Arr\head($nums) ); //  2

print_r( Arr\head([]) ); //  null
```
___
## tail() : array[a,b] -> a|null
**Lib\Arrays**

Takes the first value from an array, doesnt alter the intial array.

```php 
<?php 
/**
 * @param array $array The array.
 * @return mixed Will return the last value is array is not empty, else null.
 * @annotaion: array -> a
 */
function tail(array $array): mixed

```
Example.

```php 
<?php
$nums = [2,3,4,5,6];
print_r( Arr\tail($nums) ); //  6

print_r( Arr\tail([]) ); //  null
```
___
## toString() : String|Null -> ( Array[String] -> String )
**Lib\Arrays**

Creates a function for concatinating an array with a predefined glue. Uses join(), so none string values are cast to string as normal.

```php 
<?php 
/**
 * String|Null -> ( Array[String] -> String )
 *
 * @param string|null $glue The string to join each element. If null, will be no seperation between elements.
 * @return callable
 *
 */
function toString(?string $glue = null): callable
{
    /**
     * @param array $array Array join
     * @return string.
     */
    return function (array $array) use ($glue): string

```
Example.

```php 
<?php
$source = [
    'hi', 'there', 'how', 'are', 'you', 3, 12.7, true, null
];

// Create 2 different formats
$noSpacing = Arr\toString();
$withSpacing = Arr\toString(' ');
print_r( $noSpacing($source) ); // hitherehowareyou312.71

print_r( $withSpacing($source) ); // hi there how are you 3 12.7 1 
```
