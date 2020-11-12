# Arrays: Filter & Map

Map and Filter are the most common functional patterns that can be done in most programming language. While PHP's array_filter and array_map are very flexible, they can get long winded if you want to allow various options.

## filterOr() : ( ...() ) -> array[ab] -> array[a]
**Lib\Arrays**

Can be used with values of any type, apart from null.

```php 
<?php 
/**
 * Creates a callback for running an array through various callbacks for any true response.
 * Wrapper for creating a OR group of callbacks and running through array filter.
 *
 * @param callable ...$callables
 * @return callable
 * @annoation : ( ...() ) -> array[ab] -> array[a]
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