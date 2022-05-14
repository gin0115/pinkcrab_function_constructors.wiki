# Array Access Methods___

A selection of general functions for working with arrays.
___
## pushHead()

Creates a function which can be used to add and item to the start of the array.

```php 
/**
 * @param mixed[] $array
 * @return Closure(mixed):mixed[]
 */
function pushHead(array $array): Closure
{
    /**
     * @param mixed $value Adds value end of an array.
     * @return mixed[] New array with value on tail.
     */
    return function ($value) use ($array): array

```
Example.

```php 
$nums = [2,3,4,5,6];

// This can either be used via currying.
$nums = Arr\pushHead($nums)(1);
print_r($nums); //  [1,2,3,4,5,j6]

// Or as a custom function.
$addToMe = Arr\pushHead($nums);
print_r( $addToMe(0) ); //  [0,1,2,3,4,5,6]

```
___
## pushTail()

Pushes an item to the tail(end) of an array.

```php 
/** 
 * @param mixed[] $array
 * @return Closure(mixed):mixed[]
 */
function pushTail(array $array): callable
    /**
     * @param mixed $value Adds value start of array.
     * @return mixed[] New array with value on head.
     */
    return function ($value) use ($array): array

```
Example.

```php 
$nums = [2,3,4,5,6];

// This can either be used via currying.
$nums = Arr\pushTail($nums)(7);
print_r($nums); //  [2,3,4,5,6,7]

// Or as a custom function.
$addToMe = Arr\pushTail($nums);
print_r( $addToMe(8) ); //  [2,3,4,5,6,7,8]

```
___
## head()

Takes the first value from an array, doesn't alter the inital array.

```php 
/**
 * @param array $array The array.
 * @return mixed Will return the first value is array is not empty, else null.
 */
function head(array $array): mixed

```
Example.

```php 
$nums = [2,3,4,5,6];
print_r( Arr\head($nums) ); //  2

print_r( Arr\head([]) ); //  null
```
___
## tail() 

Takes the first value from an array, doesnt alter the intial array.

```php 
/**
 * @param array $array The array.
 * @return mixed Will return the last value is array is not empty, else null.
 */
function tail(array $array): mixed

```
Example.

```php 
$nums = [2,3,4,5,6];
print_r( Arr\tail($nums) ); //  6

print_r( Arr\tail([]) ); //  null
```
___
## toString()

Creates a function for concatenating an array with a predefined glue. Uses join(), so none string values are cast to string as normal.

```php 
/**
 * String|Null -> ( Array[A] -> String )
 *
 * @param string|null $glue The string to join each element. If null, will be no seperation between elements.
 * @return callable
 */
function toString(?string $glue = null): callable
    /**
     * @param array $array Array join
     * @return string.
     */
    return function (array $array) use ($glue): string

```
Example.

```php 
<?php
$source = [ 'hi', 'there', 'how', 'are', 'you', 3, 12.7, true, null ];

// Create 2 different formats
$noSpacing = Arr\toString();
print( $noSpacing($source) ); // hitherehowareyou312.71

$withSpacing = Arr\toString(' ');
print( $withSpacing($source) ); // hi there how are you 3 12.7 1 
```












|    []()    |                                                                                                                                                               |
| :--------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| **Arrays** | [Home](Home) • [Arrays](Arrays) • [Strings](Strings) • [Numbers](Numbers) • [Composition](Composition) • [Comparisons](Comparisons) • [Function Index](Index) |

**Arrays** \> [Access](Array--Access) : [Filter & Map](Array--Filter_Map) : [Operations](Array--Operations)
___


| Function               | Section                                  |                                                  Annotation |
| ---------------------- | ---------------------------------------- | ----------------------------------------------------------: |
| **chunk()**            | [Operations](Array--Operations)   |                   Int -> Bool -> ( Array[A] -> Array[][a] ) |
| **column()**           | [Operations](Array--Operations)   |        String -> String ⎮ Null -> ( Array[AB] -> Array[A] ) |
| **filter()**           | [Filter & Map](Array--Filter_Map) |           ( A -> Bool ) -> ( Array[A⎮B] -> Array[A⎮Empty] ) |
| **filterAnd()**        | [Filter & Map](Array--Filter_Map) |      ( ...(A -> Bool) ) -> ( Array[A⎮B] -> Array[A⎮Empty] ) |
| **filterFirst()**      | [Filter & Map](Array--Filter_Map) |                   ( A -> Bool ) -> ( Array[A⎮B] -> A⎮Null ) |
| **filterLast()**       | [Filter & Map](Array--Filter_Map) |                   ( A -> Bool ) -> ( Array[A⎮B] -> A⎮Null ) |
| **filterMap()**        | [Filter & Map](Array--Filter_Map) | ( A -> Bool ) -> ( A -> B ) -> ( Array[AB] -> [B ⎮ Empty] ) |
| **filterOr()**         | [Filter & Map](Array--Filter_Map) |      ( ...(A -> Bool) ) -> ( Array[A⎮B] -> Array[A⎮Empty] ) |
| **flatMap()**          | [Filter & Map](Array--Filter_Map) |      ( A -> B ) -> Int ⎮ Null -> ( Array[][a] -> Array[B] ) |
| **flattenByN()**       | [Operations](Array--Operations)   |                    Int ⎮ Null -> ( Array[][a] -> Array[A] ) |
| **groupBy()**          | [Operations](Array--Operations)   |                 ( A -> STRING ) -> ( Array[A] -> Array[A] ) |
| **head()**             | [Access](Array--Access)           |                                          Array[A] -> A⎮Null |
| **map()**              | [Filter & Map](Array--Filter_Map) |                      ( A -> B ) -> ( Array[A] -> Array[B] ) |
| **mapKey()**           | [Filter & Map](Array--Filter_Map) |                      ( A -> B ) -> ( Array[A] -> Array[A] ) |
| **mapWith()**          | [Filter & Map](Array--Filter_Map) |     ( A -> Array[B] ) -> ...B -> ( Array[A] -> Array[A⎮B] ) |
| **partition()**        | [Operations](Array--Operations)   | ( A ⎮ B -> Bool ) -> ( Array[A ⎮ B] -> Array[Array[A][b]] ) |
| **pushHead()**         | [Access](Array--Access)           |                             Array[A] -> ( B -> Array[B,A] ) |
| **pushTail()**         | [Access](Array--Access)           |                             Array[A] -> ( B -> Array[B,A] ) |
| **replace()**          | [Operations](Array--Operations)   |                   ...Array[B] -> ( Array[A] -> Array[A⎮B] ) |
| **replaceRecursive()** | [Operations](Array--Operations)   |                   ...Array[B] -> ( Array[A] -> Array[A⎮B] ) |
| **sumWhere()**         | [Operations](Array--Operations)   |         ( A -> Int ⎮ Float ) -> ( Array[A] -> Int ⎮ Float ) |
| **tail()**             | [Access](Array--Access)           |                                          Array[A] -> A⎮Null |
| **toJson()**           | [Access](Array--Access)           |                               Int -> Int -> ( A -> String ) |
| **toObject()**         | [Access](Array--Access)           |                                   A -> ( Array[B] -> A[B] ) |
| **toString()**         | [Access](Array--Access)           |                       String⎮Null -> ( Array[A] -> String ) |
