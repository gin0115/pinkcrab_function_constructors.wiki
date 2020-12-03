| []()  |   |
|:------:|-------:|
| **Arrays : Filter & Map** | [Home](wiki/Home) • [Arrays](Arrays) • [Strings](wiki/Strings) • [Numbers](wiki/Numbers) • [Composition](wiki/Composition) • [Comparisons](wiki/Comparisons) • [Function Index](wiki/Index) |

**Arrays** \> [Access](Array--Access) : [Filter & Map](Array--Filter_Map) : [Operations](Array--Operations)
___

Map and Filter are the most common functional patterns that can be done in most programming language. While PHP's array_filter and array_map are very flexible, they can get long winded if you want to allow various options.
___
## filter() : ( A -> Bool ) -> ( Array[A|B] -> Array[A|Empty] )
**Lib\Arrays**

Just acts as wrapper for array_filter allowing for partial application and currying.

```php 
<?php 
/**
 * @param callable $callable The function to apply to the array.
 * @return callable
 * @annoation : ( A -> Bool ) -> ( Array[A|B] -> Array[A|Empty] )
 */
function filter(callable $callable): callable
{
    /**
     * @param array $source Array to filter
     * @return array Filtered array.
     */
    return function (array $source) use ($callable): array

// Example
$names = ["James Smith", "Betty Jones", "Sam Power", "Rebecca Smith"];

// Creating a custom filter function, using filterOr
$isSmith = Arr\filter(Str\contains('Smith'));


print_r($isSmith( $names )); //  ["James Smith", "Rebecca Smith"]

```
___
## filterOr() : ( ...( A -> Bool) ) -> ( Array[Ab] -> Array[A|Null] )
**Lib\Arrays**

Alows the passing of multiple callbacks to create a custom array filter. This will return true if any of the callables are matched. The callables are called in the order they are passed, so it sometimes pays to pass the cheaper (operationally) conditionals in first.

```php 
<?php 
/**
 * @param callable ...$callables
 * @return callable
 * @annoation : ( ...( A -> Bool) ) -> ( Array[Ab] -> Array[A|Null] )
 */
function filterOr(callable ...$callables): callable
{
    /**
     * @param array $source Array to filter
	 * @return array Filtered array.
     */
    return function (array $source) use ($callables): array
}

// Example
$names = ["James Smith", "Betty Jones", "Sam Power", "Rebecca Smith"];

// Creating a custom filter function, using filterOr
$isSmithOrJones = Arr\filterOr(
    Str\contains('Smith'), 
    Str\contains('Jones')
);


print_r($isSmithOrJones( $names )); //  ["James Smith", "Betty Jones", "Rebecca Smith"]

```
___
## filterAnd() : ( ...( A -> Bool) ) ->  ( Array[Ab] -> Array[A|Null] )
**Lib\Arrays**

The filterOr, filterAnd takes a collection of callbacks to create a custom filter. Unlike filterOr, this requires that all conditionals pass.

```php 
<?php 
/**
 * @param callable ...$callables
 * @return callable
 * @annoation : ( ...( A -> Bool) ) -> ( Array[Ab] -> Array[A|Null] )
 */
function filterAnd(callable ...$callables): callable
{
    /**
     * @param array $source Array to filter
	 * @return array Filtered array.
     */
    return function (array $source) use ($callables): array
}

// Example
$names = ["Sam Smith", "Sam Jones", "Sam Power", "Rebecca Power"];

// Creating a custom filter function, using filterOr
$isSamAndPower = Arr\filterAnd(
    Str\contains('Power'), 
    Str\contains('Sam')
);


print_r($isSamAndPower( $names )); //  ["Sam Power"]

```
___
## filterFirst() : ( A -> Bool ) -> ( Array[A|B] -> Array[A⎮Empty] )
**Lib\Arrays**

Applies the filter passed to an array and returns the first value. The array must be sorted first, as fiterFirst() doenst do any sorting.

```php 
<?php 
/**
 * @param callable $func
 * @return callable
 * @annoation :( A -> Bool ) -> ( Array[A|B] -> Array[A⎮Empty] )
 */
function filterFirst(callable $func): callable
{
    /**
     * @param array $array The array to filter
     * @return mixed|null The first element from the filtered array or null if filter returns empty
     */
    return function (array $array) use ($func) 
}

// Example
$names = ["Sam Smith", "Barry Smith", "Sam Power", "Rebecca Smith"];

// Creating a custom filter function, using filterFirst
$firstSmith = Arr\filterFirst(
    Str\contains('Smith'), 
);


print_r($firstSmith( $names )); //  ["Sam Smith"]

```
___ 
## filterLast() : ( A -> Bool ) -> ( Array[Ab] -> Array[A⎮Empty])
**Lib\Arrays**

Like filter first, but returns the last element or null.

```php 
<?php 
/**
 * @param callable $func
 * @return callable
 * @annoation : ( A -> Bool ) -> ( Array[Ab] -> Array[A⎮Empty])
 */
function filterLast(callable $func): callable
{
    /**
     * @param array $array The array to filter
     * @return mixed|null The first element from the filtered array or null if filter returns empty
     */
    return function (array $array) use ($func) 
}

// Example
$names = ["Sam Smith", "Barry Smith", "Sam Power", "Rebecca Smith"];

// Creating a custom filter function, using filterLast
$lastSmith = Arr\filterLast(
    Str\contains('Smith'), 
);


print_r($lastSmith( $names )); //  ["Rebecca Smith"]

```
___
## filterMap() : ( A -> Bool ) -> ( A -> B ) -> ( Array[A|B] -> [B|Empty] )
**Lib\Arrays**

Takes an array, applies a filter function, then runs the resulting array through an a map function.

```php 
<?php 
/**
 * @param callable $filter Function to of filter contents
 * @param callable $map Function to map results of filter funciton.
 * @return callable
 * @annoation : ( A -> Bool ) -> ( A -> B ) -> ( Array[A|B] -> [B|Empty] )
 */
function filterMap(callable $filter, callable $map): callable
{
    /**
     * @param array $array The arry to filter then map.
     * @return array
     */
    return function (array $array) use ($filter, $map): array
}

// Example
$nums = [1,2,3,4,5,6,7,8,9,10];

// Create a filterMapper which extracts all even numbers and doubles them
$doubledEvenNumbers = Arr\filterMap(
    function ($a) { // is even
        return $a % 2 === 0;
    },
    function ($b) { // double it
        return $b * 2;
    }
);

print_r($doubledEvenNumbers( $nums )); //  [4,8,12,16,18,20]

```
___
## map() : ( A -> B ) -> ( Array[A] -> Array[B] )
**Lib\Arrays**

Just acts as wrapper for array_filter allowing for partial application and currying.

```php 
<?php 
/**
 *
 * ( A -> B ) -> ( Array[A] -> Array[B] )
 *
 * @param callable $func Callback to apply to each element in array.
 * @return callable
 */
function map(callable $func): callable
{
    /**
	 * @param array $array The array to map
	 * @return array
	 */
	return function (array $array) use ($func): array

// Example
$nums = [1,2,3,4,5];

// Creating a custom filter function, using filterOr
$addOne = Arr\map(fn($e) => $e + 1);


print_r( $addOne($nums) ); //  [2,3,4,5,6]

// FizzBuzz
$fizzBuzz = function ($e) {
    $fizz = $e % 3 === 0 ? 'FIZZ' : '';
    $buzz = $e % 5 === 0 ? 'BUZZ' : '';

    return !empty($fizz . $buzz) ? $fizz . $buzz . "({$e})" : strval($e);
};
$doFizzBuzz = Arr\map($fizzBuzz);
print_r($doFizzBuzz(range(1, 24)));
/*
  [0] => 1
  [1] => 2
  [2] => FIZZ(3)
  [3] => 4
  [4] => BUZZ(5)
  [5] => FIZZ(6)
  [6] => 7
  [7] => 8
  [8] => FIZZ(9)
  [9] => BUZZ(10)
  [10] => 11
  [11] => FIZZ(12)
  [12] => 13
  [13] => 14
  [14] => FIZZBUZZ(15)

*/
```
___
## mapKey() : ( A -> B ) -> ( Array[A] -> Array[A] )
**Lib\Arrays**

Just acts as wrapper for array_filter allowing for partial application and currying.

```php 
<?php 
/**
 * ( A -> B ) -> ( Array[A] -> Array[A] )
 *
 * @param callable $func
 * @return callable{
 * @annoation : ( A -> B ) -> ( Array[A] -> Array[A] )
 */
function mapKey(callable $func): callable
{
    return function (array $array) use ($func): array

// Example
$data = [ 'a'=>1,'b'=>2,'c'=>3 ];

// If they key is a, make it e
$makeAs_Es = Arr\mapKey(function($e){
    return $e === 'a' ? 'e' : $e;
});


print_r( $makeAs_Es($data) ); //  ['e' => 1, 'b'=>2,'c'=>3]

// Overwriting keys.

// If they key is a, make it b, b=>2 will overwrite the newly created b=>1 (from a=>1)
$makeAs_Bs = Arr\mapKey(function($e){
    return $e === 'a' ? 'b' : $e;
});


print_r( $makeAs_Bs($data) ); //  ['b'=>2,'c'=>3]

```
___
## mapWith() : ( A -> Array[B] ) -> ...B  -> ( Array[A] -> Array[AB] )
**Lib\Arrays**

This allows the passing of additional data into an array map. The passed data can be any type is as variadics. 

This is very useful for mapping objects/array with data only avliable at runtime.

```php 
<?php 
/**
 * ( A -> Array[B] ) -> ...B  -> ( Array[A] -> Array[AB] )
 *
 * @param callable $func
 * @return callable
 */
function mapWith(callable $func, ...$data): callable
{
    return function (array $array) use ($func, $data): array

// Example
$names = [ 'James', 'Kim', 'Sam', 'Jane' ];

// If they key is a, make it e
$mapWithStuff = Arr\mapWith(
    function($e, $additional){
        return [
            'name' => $e, 
            'a'=>$additional[0] . $e,
            'b'=>$additional[1] . $e, 
        ];
    },
    'foo_',
    'bar-'
);


print_r( $mapWithStuff($names) ); //  [['name'=>'James, 'a'=>'foo_James', 'b'=>bar-James'],['name'=>'Kim'..]


```
___

## flatMap() : ( A -> B ) -> Int|Null  -> ( Array[][A] -> Array[B] )
**Lib\Arrays**

flatMap combines the flattenByN function and array map. Allowing each element to be run through the map function, as it is flattened.

Like flattenByN, you can denote how many nodes deep you want to flatten. This is ideal for turns an array of arrays of ids and resolving into objects.

**PLEASE NOTE ALL KEYS ARE LOST WHEN USING THIS**

Best used with arrays of simple data, using pipes or function composition to create more complex flatMaps can be done for specific usecases.

```php 
<?php 
/**
 * ( A -> B ) -> Int|Null  -> ( Array[][A] -> Array[B] )
 *
 * @param callable $function The function to map the element. (Will no be called if resolves to array)
 * @param int|null $n Depth of nodes to flatten. If null will flatten to n
 * @return callable{
 */
function flatMap(callable $function, ?int $n = null): callable
    /**
     * @param array $array
     * @return array
     */
    return function (array $array) use ($n, $function): array 

// Imagine this is a list of term ids for a various taxonomies, for each post.
$categories = [
        1232 => [ [12,345,675], [342,65745,8656] ],
        478 => [ [32,534,5645], [232,4543,4534] ],
        456 => [ [3423,89,32423], [5645,897,546] ],
        ];

// Lets extract just an array of term ids.
$extractTermIds = Arr\flatMap(
    function($e){
        // If we have an int, run through some function, else return as is.
        // This will still pass arrays through.
        return is_int($e) ? get_term($e) : $e;
    },
    2 // We need to go 2 layer deep to get our ids.
);


print_r( $extractTermIds($categories) ); //[[term_id => 12, name => 'Bikes'], [term_id => 345, name => 'Sunglasses'],....]

```
The above example would yeild a array of arrays if we only went 1 node deeps
```php 
<?php
$extractTermIds = Arr\flatMap(
    function($e){ return is_int($e) ? get_term($e) : $e; },
    1
);
print_r( $extractTermIds($categories) ); // [ [12,345,675], [342,65745,8656], [32,534,5645], [232,4543,4534], .... ]


```

___