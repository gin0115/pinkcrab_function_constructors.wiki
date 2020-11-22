| []()  |   |
|:------:|-------:|
| **Arrays : Access** | [Home](../Home) • [Arrays](../Arrays) • [Strings](../Strings) • [Numbers](../Numbers) • [Composition](../Composition) • [Comparisons](../Comparisons) • [Function Index](../Index) |

**Arrays** \> [Access](Array_Access) : [Filter & Map](Array_Filter_Map) : [Operations](Array_Operations)
___

A selection of general functions for working with arrays.
___
## pushHead() : ( array[a] ) -> ( b -> array[b,a] )
**Lib\Arrays**

Pushes an item to the head(start) of an array.

```php 
<?php 
/**
 * @param array $array
 * @return callable
 * @annotaion: ( array[a] ) -> ( b -> array[b,a] )
 */
function pushHead(array $array): callable
{
    /**
     * @param mixed $value Adds value end of an array.
     * @return array New array with value on tail.
     */
    return function ($value) use ($array): array

// Example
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
 * @param array $array
 * @return callable
 * @annotaion: array[a] -> ( b -> array[a,b] )
 */
function pushTail(array $array): callable
{
    /**
     * @param mixed $value Adds value start of array.
     * @return array New array with value on head.
     */
    return function ($value) use ($array): array

// Example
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

// Example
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

// Example
$nums = [2,3,4,5,6];
print_r( Arr\tail($nums) ); //  6

print_r( Arr\tail([]) ); //  null
```
