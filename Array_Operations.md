# Arrays: Filter & Map

A selection of functions for working with arrays, including groupBy, flattenByN, chunk, column and more
___
## filter() : ( a -> bool ) -> ( array[a|b] -> array[a|empty] )
**Lib\Arrays**

Just acts as wrapper for array_filter allowing for partial application and currying.

```php 
<?php 
/**
 * @param callable ...$callables
 * @return callable
 * @annoation : (array -> a) -> ( array -> array )
 */
function groupBy(callable $function): callable
{
    /**
     * @param array $array The array to be grouped
     * @return array Grouped array.
     */
    return function (array $array) use ($function): arra

// Example
$names = ["James Smith", "Betty Jones", "Jane Power", "Rebecca Smith"];

// Creating a custom filter function, using filterOr
$groupByFirstLetter = Arr\filter(function($e){
    return $e[0];
});


print_r($groupByFirstLetter( $names )); //  ["J" => ["James Smith", "Jane Power"], "B" => ["Betty Jones"],...]

```
___