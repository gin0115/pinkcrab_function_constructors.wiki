# Arrays: Operations

A selection of functions for working with arrays, including groupBy, flattenByN, chunk, column and more
___
## groupBy() : (array -> a) -> ( array -> array )
**Lib\Arrays**

This allows you to group an array of arrays under a new key, which is determined by the callback passed in. Can be used to group users by role, events by month etc.

```php 
<?php 
/**
 * @param callable $function
 * @return callable
 * @annoation : (array -> a) -> ( array -> array )
 */
function groupBy(callable $function): callable
{
    /**
     * @param array $array The array to be grouped
     * @return array Grouped array.
     */
    return function (array $array) use ($function): array

// Example
$names = ["James Smith", "Betty Jones", "Jane Power", "Rebecca Smith"];

$groupByFirstLetter = Arr\groupBy(function($e){
    return $e[0];
});

print_r($groupByFirstLetter( $names )); //  ["J" => ["James Smith", "Jane Power"], "B" => ["Betty Jones"],"R" => ["Rebecca Smith"]]

```
___
## chunk() : ( int -> bool ) -> ( array -> array )
**Lib\Arrays**

Chunk any array into any sized sub arrays, useful for preparing batch processes. 
*Array can be preserved (just as array_chunk), defualts to false.*

```php 
<?php 
/**
 * @param int $count The max size of each chunk.
 * @param bool $preserveKeys Should inital keys be kept. Default false.
 * @return callable
 * @annoation : (array -> a) -> ( array -> array )
 */
function chunk(int $count, bool $preserveKeys = false): callable
{
    /**
	 * @param array $array Array to chunk
	 * @return array
	 */
	return function (array $array) use ($count, $preserveKeys): array

// Example
$names = ["James Smith", "Betty Jones", "Jane Power", "Rebecca Smith"];

$inPairs = Arr\chunk(2);

print_r($inPairs( $names )); //  [["James Smith", "Betty Jones"],["Jane Power", "Rebecca Smith]]

```