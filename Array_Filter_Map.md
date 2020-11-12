# Arrays: Filter & Map

Map and Filter are the most common functional patterns that can be done in most programming language. While PHP's array_filter and array_map are very flexible, they can get long winded if you want to allow various options.

## filterOr() : ( ...() ) -> array[ab] -> array[a]
**Lib\Arrays**

Alows the passing of multiple callbacks to create a custom array filter. This will return true if any of the callables are matched. The callables are called in the order they are passed, so it sometimes pays to pass the cheaper (operationally) conditionals in first.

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

## filterAnd() : ( ...() ) -> array[ab] -> array[a]
**Lib\Arrays**

The filterOr, filterAnd takes a collection of callbacks to create a custom filter. Unlike filterOr, this requires that all conditionals pass.

```php 
<?php 
/**
 * Creates a callback for running an array through various callbacks for all true response.
 * Wrapper for creating a AND group of callbacks and running through array filter.
 *
 * @param callable ...$callables
 * @return callable
 * @annoation : ( ...() ) -> array[ab] -> array[a]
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
$isSamAndPower = Arr\filterOr(
    Str\contains('Power'), 
    Str\contains('Sam')
);


print_r($isSamAndPower( $names )); //  ["Sam Power"]

```