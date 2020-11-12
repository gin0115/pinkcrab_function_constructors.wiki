# Arrays: Filter & Map

Map and Filter are the most common functional patterns that can be done in most programming language. While PHP's array_filter and array_map are very flexible, they can get long winded if you want to allow various options.

## filter() : ( (a -> bool) ) -> array[ab] -> array[a|null]
**Lib\Arrays**

Just acts as wrapper for array_filter allowing for partial application and currying.

```php 
<?php 
/**
 * Use array_filter as a patial.
 *
 * @param callable $callable The function to apply to the array.
 * @return callable
 * @annoation : ( (a -> bool) ) -> ( array[ab] ) -> array[a|null]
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

## filterOr() : ( ...(a -> bool) ) -> array[ab] -> array[a|null]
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
 * @annoation : ( ...(a -> bool) ) -> array[ab] -> array[a|null]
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

## filterAnd() : ( ...(a -> bool) ) -> array[ab] -> array[a|null]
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
 * @annoation : ( ...(a -> bool) ) -> array[ab] -> array[a|null]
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

## filterFirst() : (a -> bool) -> ( array[ab] ) -> a|null
**Lib\Arrays**

Applies the filter passed to an array and returns the first value. The array must be sorted first, as fiterFirst() doenst do any sorting.

```php 
<?php 
/**
 * Returns a callable for running array filter and getting the first value.
 *
 * @param callable $func
 * @return callable
 * @annoation : (a -> bool) -> ( array[ab] ) -> a|null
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

## filterLast() : (a -> bool) -> ( array[ab] ) -> a|null
**Lib\Arrays**

Like filter first, but returns the last element or null.

```php 
<?php 
/**
 * Returns a callable for running array filter and getting the first value.
 *
 * @param callable $func
 * @return callable
 * @annoation : (a -> bool) -> ( array[ab] ) -> a|null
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