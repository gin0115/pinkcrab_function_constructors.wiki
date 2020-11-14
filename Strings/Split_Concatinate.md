# Strings : Split & Concatinate

**Strings** > [Formatting](Formatting) | [Contains & Replace](Contains_Replace) | [Split & Concatinate](Split_Concatinate) | [Sub Strings](Sub_Strings)

___
## prepend() : ( string ) -> ( string -> string )
**Lib\Strings**

Prepend lets us define a fixed value, which can then be prepended onto any values we wish.

```php 
<?php 
/**
 * @param string $prepend
 * @return callable
 * @annotation : ( string ) -> ( string -> string )
 */
function prepend(string $prepend): callable
{
    /**
     * @param string $string
     * @return string
     */
    return function (string $string) use ($prepend): string

$addUnderscores = Str\prepend('__');
print_r($addUnderscores('Name')); // __Name
print_r($addUnderscores('Stuff')); // __Stuff

```

___
## append() : ( string ) -> ( string -> string )
**Lib\Strings**

Prepend lets us define a fixed value, which can then be prepended onto any values we wish.

```php 
<?php 
/**
 * @param string $append
 * @return callable
 * @annotation : ( string ) -> ( string -> string )
 */
function append(string $append): callable
{
    /**
     * @param string $string
     * @return string
     */
    return function (string $string) use ($append): string

$addUnderscores = Str\append('__');
print_r($addUnderscores('Name')); // Name__
print_r($addUnderscores('Stuff')); // Stuff__

```