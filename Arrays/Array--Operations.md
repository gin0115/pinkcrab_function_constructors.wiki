| []()  |   |
|:------:|-------:|
| **Arrays : Operations** | [Home](wiki/Home) • [Arrays](Arrays) • [Strings](wiki/Strings) • [Numbers](wiki/Numbers) • [Composition](wiki/Composition) • [Comparisons](wiki/Comparisons) • [Function Index](wiki/Index) |

**Arrays** \> [Access](Array--Access) : [Filter & Map](Array--Filter_Map) : [Operations](Array--Operations)
___

A selection of functions for working with arrays, including groupBy, flattenByN, chunk, column and more
___
## groupBy() : ( A -> STRING ) -> ( Array -> Array )
**Lib\Arrays**

This allows you to group an array of arrays under a new key, which is determined by the callback passed in. Can be used to group users by role, events by month etc.

```php 
<?php 
/**
 * (A -> STRING) -> ( Array -> Array ) 
 *
 * @param callable $function
 * @return callable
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
## chunk() : Int -> Bool  -> ( Array[A] -> Array[][A] )
**Lib\Arrays**

Chunk any array into any sized sub arrays, useful for preparing batch processes. 
*Array can be preserved (just as array_chunk), defualts to false.*

```php 
<?php 
/**
 * Int -> Bool  -> ( Array[A] -> Array[][A] ) 
 *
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
## column() : String -> String|Null -> ( Array[AB] -> Array[A] )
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
## flattenByN() : Int|Null  -> ( Array[][A] -> Array[A] )
**Lib\Arrays**

Array flatten is probably one of the most common functions for arrays for developers and frameworks to introduce. flattenByN() takes the common array_flatten and gives the option to set the number of nodes to flatten to.

**PLEASE NOTE THIS WILL REMOVE ALL KEYS FROM FLATTENED NODES**

If you wish to apply a mapper to each node as its flattened, please see flatMap().

```php 
<?php 
/**
 * @param int|null $n Depth of nodes to flatten. If null will flatten to n
 * @return callable
 * @annoation : Int|Null  -> ( Array[][A] -> Array[A] )
 */
function flattenByN(?int $n = null): callable
{
    /**
	 * @param array $array Array to flatten
	 * @return array
	 */
	return function (array $array) use ($n): array

// Example
$example = [
    [1],[2,3],[[4]],[5,6,[7,[[[8]]],[9]]]
];

$depth1 = Arr\flattenByN(1);
$depth2 = Arr\flattenByN(2);
$depth3 = Arr\flattenByN(3);
$depthN = Arr\flattenByN();

print_r($depth1( $example )); //  [1,2,3,[4],5,6,[7,[[[8]]],[9]]]
print_r($depth2( $example )); //  [1,2,3,4,5,6,7,[[[8]]],[9]]
print_r($depth3( $example )); //  [1,2,3,4,5,6,7,[[8]],9]
print_r($depthN( $example )); //  [1,2,3,4,5,6,7,8,9]

```

___
## replace() : ...Array[B] -> ( Array[A] -> Array[A|B] )
**Lib\Arrays**

Acts as a wrapper for **array_replace()**, where you can pass in arrays of values to repplace with. 

Unlike replaceRecursive this only works with simple flat 1d arrays. 

Uses the keys from the arrays passed in with replacements to denote where to update. If they key in the replacment array, doesnt exist in the base array, it will be created.

```php 
<?php 
/**
 * @param array ...$with The array values to replace with
 * @return callable
 * @annoation : ( ...array[b] ) -> ( array[a] -> array[a|b] )
 */
function replace(array ...$with): callable
{
	/**
	 * @param array $array The array to have elements replaced from.
	 * @return array Array with replacements.
	 */
    return function (array $array) use ($with): array

// Example
$base =["orange", "banana", "apple", "raspberry"];
$replacements =[0 => "pineapple", 4 => "cherry"];
$replacements2 =[0 => "grape"];

$replaceItems = Arr\replace($replacements,$replacements2);

print_r($replaceItems( $base )); //  ['grape','banana','apple','raspberry','cherry']
```
___
## replaceRecursive() : ( ...array[b] ) -> ( array[a] -> array[a|b] )
**Lib\Arrays**

Acts as a wrapper for **array_replace_recursive()**, where you can pass in arrays of values to repplace with. 

Works with Multidimensal arrays, just ensure both base and replacements have the same keys.

```php 
<?php 
/**
 * @param array ...$with The array values to replace with
 * @return callable
 * @annoation : ( ...array[b] ) -> ( array[a] -> array[a|b] )
 */
function replaceRecursive(array ...$with): callable
{
	/**
	 * @param array $array The array to have elements replaced from.
	 * @return array Array with replacements.
	 */
    return function (array $array) use ($with): array

// Example
$base = [
    'citrus'  => ['orange'],
    'berries' => ['apple', 'raspberry'],
];

// Values to replace with.
$replacements = [
    'citrus'  => ['pineapple'],
    'berries' => ['blueberry'],
];

$replaceItems = Arr\replaceRecursive($replacements);

print_r($replaceItems( $base )); //  ['citrus'  => [ 'pineapple'],'berries' => [ 'blueberry', raspberry'],]
```

___
## sumWhere() : ( A -> Int|Float ) -> ( Array[A] -> Int|Float )
**Lib\Arrays**

Allows you to pass a funciton which can be used to extract a value from an array element and use that to do a sum of all elements in an array.

```php 
<?php 
/**
 * @param callable $function The function to return the value for array sum
 * @return callable
 * @annotation : ( a -> int|float ) -> ( array -> int|float )
 */
function sumWhere(callable $function): callable
{
    /**
	 * @param array $array Array to do sum() on.
	 * @return int|float The total.
	 */
	return function (array $array) use ($function): int|float

// Example
$data = [
    (object)['id' => 1,
    'cost' => 12.55
    ],
    (object)['id' => 3,
    'cost' => 2.45
    ],
    (object)['id' => 34,
    'cost' => 99.99
    ],
    (object)['id' => 12,
    'cost' => 100.01
    ],
];

$costSum = Arr\sumWhere(function ($e) {
    return $e->cost;
});

print_r($costSum( $data )); //  215.00
```

___
## partition() : ( A|B -> Bool ) -> ( Array[A|B] -> Array[Array[A][B]] )
**Lib\Arrays**

Allows for simple grouping based on truthy result of a callback passed through to each element of a function. 

The results of the callback will be cast to (bool), but best to return a boolean.

Unlike groupBy(), partition can only split an array into 2 sub arrays, if you need more than 2, use groupBy()

```php 
<?php 
/**
  * ( A|B -> Bool ) -> ( Array[A|B] -> Array[Array[A] ARRAY[B]] )
 *
 * @param callable $function
 * @return callable
 */
function partition(callable $function): callable
{
    return function (array $array) use ($function): array

// Example
$isEven = function ($e) {
    return $e % 2 === 0;
};

$sortByOddEven = Arr\partition($isEven);

$data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

print_r($sortByOddEven($data));
/* 
[
    [0] => [1,3,5,7,9],
    [1] => [2,4,6,8,10]
]
*/

// If you combine with arrayKeys, you can easily return a value.

$partitionWithLabels = F\pipe(
    Arr\partition($isEven),
    Arr\mapKey(fn($e) => $e ? 'EVEN' : 'ODD')
);

print_r($partitionWithLabels($data));
/* 
[
    [ODD] => [1,3,5,7,9],
    [EVEN] => [2,4,6,8,10]
]
*/
```

