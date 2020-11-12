# Compilers

We have a range of functions which can be used to compile arrays, string, accumulators and more. All of the compilers are immuteable, so can be passed around as variables without worrying about side effects.

## Array Compilers
These all work on the same premis, you start by inserting your intiali value. You can then either add a new element or recall the current contents.

```php
<?php 
$arrayCompiler = Arr\arrayCompiler(['First']);
$arrayCompiler = $arrayCompiler('Second');
$arrayCompiler = $arrayCompiler('Third');
print_r($arrayCompiler()); // ['First', 'Second', 'Third']
$arrayCompiler = $arrayCompiler('Fourth');
print_r($arrayCompiler()); // ['First', 'Second', 'Third', 'Fourth]
```

If nothing OR null is passed into the callable, it will reutrn the contents. False is treated as false and doesnt return the contents.

## arrayCompiler()
### Lib: Arrays
### ( array -> fn(a) ) -> fn(a) -> fn(a)|array[a]
- ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) `#f03c15`
```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
Can be used with values of any type, apart from null.
```php 
<?php 
/**
 * Compiles an array if a value is passed.
 * Reutrns the array if nothing passed.
 *
 * @param array $inital Sets up the inner value.
 * @return callable
 */
function arrayCompiler(array $inital = []): callable
{
    /**
     * @param mixed $value Adds value to inner array if value set, else reutrns.
     * @return callable|mixed Will reutrn a new callable if value passed, else contents.
     */
    return function ($value = null) use ($inital): callable|array
}

// Example
$arrayCompiler = Arr\arrayCompiler(['First']);
$arrayCompiler = $arrayCompiler('Second');
$arrayCompiler = $arrayCompiler('Third');
print_r($arrayCompiler()); // ['First', 'Second', 'Third']
$arrayCompiler = $arrayCompiler(4);
$arrayCompiler = $arrayCompiler([5]);
$arrayCompiler = $arrayCompiler(true);
print_r($arrayCompiler()); // ['First', 'Second', 'Third', 4, [5], true]

```