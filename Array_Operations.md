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
 * @annoation : ( int -> bool ) -> ( array -> array )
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
___
## column() : ( string -> string|null ) -> ( array -> array )
**Lib\Arrays**

Extract a column from an array, using an additional coloumn as a key if necessary.
If an existing key is reused, the old value will be overwritten.

```php 
<?php 
/**
 * @param string $column Column to retirve.
 * @param string $key Use column for assigning as the index. Defualts to numeric keys if null.
 * @return callable
 * @annoation : ( string -> string|null ) -> ( array -> array )
 */
function column(string $column, ?string $key = null): callable
{
    /**
     * @param array $array
     * @return array
     */
    return function (array $array) use ($column, $key): array

// Example
$names = [
        ['userRef' => 'smi2', 'name' => 'James Smith', 'accType' => 'reg', ....], 
        ['userRef' => 'jon4', 'name' => 'Betty Jones', 'accType' => 'reg', ....], 
        ['userRef' => 'pow1', 'name' => 'Jane Power', 'accType' => 'staff', ....], 
        ['userRef' => 'smi78', 'name' => 'Rebecca Smith', 'accType' => 'reg', ....]
    ];

$byUserRef = Arr\column('name', 'userRef');

print_r($byUserRef( $names )); //  ['smi2' => 'James Smith, 'jon4' => 'Betty Jones, 'pow1' => 'Jane Power, 'smi78' => 'Rebecca Smith]

```

___
## flattenByN() : ( int|null ) -> ( array -> array )
**Lib\Arrays**

Array flatten is probably one of the most common functions for arrays for developers and frameworks to introduce. flattenByN() takes the common array_flatten and gives the option to set the number of nodes to flatten to.

**PLEASE NOTE THIS WILL REMOVE ALL KEYS FROM FLATTENED NODES**

If you wish to apply a mapper to each node as its flattened, please see flatMap().

```php 
<?php 
/**
 * @param int|null $n Depth of nodes to flatten. If null will flatten to n
 * @return callable
 * @annoation : ( int|null ) -> ( array -> array )
 */
function flattenByN(?int $n = null): callable
{
    /**
	 * @param array $array Array to flatten
	 * @return array
	 */
	return function (array $array) use ($n): array

// Example
$names = [
        ['userRef' => 'smi2', 'name' => 'James Smith', 'accType' => 'reg', ....], 
        ['userRef' => 'jon4', 'name' => 'Betty Jones', 'accType' => 'reg', ....], 
        ['userRef' => 'pow1', 'name' => 'Jane Power', 'accType' => 'staff', ....], 
        ['userRef' => 'smi78', 'name' => 'Rebecca Smith', 'accType' => 'reg', ....]
    ];

$byUserRef = Arr\column('name', 'userRef');

print_r($byUserRef( $names )); //  ['smi2' => 'James Smith, 'jon4' => 'Betty Jones, 'pow1' => 'Jane Power, 'smi78' => 'Rebecca Smith]

```
