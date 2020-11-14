# Strings : SubStrings

**Strings** > [Formatting](Formatting) | [Contains & Replace](Contains_Replace) | [Split & Concatinate](Split_Concatinate) | [Sub Strings](Sub_Strings)

___
## replaceSubString() : String -> Int -> Int|Null -> ( String -> String )
**Lib\Strings**

Replaces a substring and all following text if required. Uses **substr_replace()** under the hood.

Passing a value of 0 to the length, will stop at the end of the subsstring inserted.

```php 
<?php 
/**
 * String -> Int -> Int|Null -> ( String -> String )
 *
 * @param string $replace The value to replace in passed string
 * @param int $offset The offset to start, negative numbers count back from end.
 * @param int|null $length Numer of chars to stop replacing at end of replacement.
 */
function replaceSubString(
    string $replace,
    int $offset = 0,
    ?int $length = null
): callable {
    /**
     * @param string $string
     * @return string
     */
    return function (string $string) use ($replace, $offset, $length): string

// Example 

$atStart = Str\replaceSubString('PHP');
$startAt10 = Str\replaceSubString('PHP', 10);
$startAt10For5 = Str\replaceSubString('PHP', 10, 5);

$string = "abcdefghijklmnopqrstuvwxyz";

print $atStart($string) // 'PHP'
print $startAt10($string) // 'abcdefghijPHP'
print $startAt10For5($string) // 'abcdefghijPHPpqrstuvwxyz'

```

