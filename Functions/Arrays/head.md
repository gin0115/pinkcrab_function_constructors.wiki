## pushHead()

### Namespace: `PinkCrab\FunctionConstructors\Arrays`

## Description

Creates a Closure using an array which can then be used to push a value to the head of the array.

***
## Syntax

```php
/**
 * @param array<int|string, mixed> $array
 * @return Closure(mixed):array<int|string, mixed>
 */
function pushHead(array $array): Closure
```
***
## Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| `$array` | `array<int\|string, mixed>` | The array to push to. |

***
## Return Value

| Type | Description |
| ---- | ----------- |
| `Closure(mixed):array<int\|string, mixed>` | A closure which can be used to push a value to the head of the array. |

***
## Examples

<details>
<summary>Commonly used Namespace Alias in Examples</summary>

Throughout these docs, we use the following alias for namespaces.
* Arr = `PinkCrab\FunctionConstructors\Arrays`
* Str = `PinkCrab\FunctionConstructors\Strings`
* Num = `PinkCrab\FunctionConstructors\Numbers`
* Obj = `PinkCrab\FunctionConstructors\Objects`
* F = `PinkCrab\FunctionConstructors\GeneralFunctions`
* C = `PinkCrab\FunctionConstructors\Comparisons`
</details>

****
### Creating as a custom invokable closure

```php
$initialArray = [1, 2, 3];
$pushedToHeadOfInitial = Arr\pushHead($initialArray);

// Pushes 4 to the head of the array.
$pushedToHeadOfInitial(4);
// Returns [4, 1, 2, 3]
```

### Using as a higher order function

```php

$initialArray = [1, 2, 3];
$data = ['foo' => [1,2,3,4,5,6], 'bar' => null];

// Pluck the foo array, count it and push to the head of the initial array.
$newData = F\pipe( $data['foo'], 'count', Arr\pushHead($initialArray) );
// Returns [6,1,2,3]
```

### Calling inline as a curried function

```php
new Example();
```

****
## Notes

***
## See Also

***
## Related Functions

## External Links
