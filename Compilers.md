# Compilers

We have a range of functions which can be used to compile arrays, string, accumulators and more. All of the compilers are immuteable, so can be passed around as variables without worrying about side effects.

# Array Compilers
These all work on the same premis, you start by inserting your intiali value. You can then either add a new element or recall the current contents.
If nothing OR null is passed into the callable, it will reutrn the contents. False is treated as false and doesnt return the contents.

## arrayCompiler()
**Lib\Arrays**

Can be used with values of any type, apart from null.


```diff
+ ( array -> ( a|null ) ) -> ( a|null )|array[a]
```
```php 
<?php 
/**
 * Compiles an array if a value is passed.
 * Reutrns the array if nothing passed.
 *
 * @param array $inital Sets up the inner value.
 * @return callable
 * @annoation : ( array -> ( a|null ) ) -> ( a|null )|array[a]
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

## arrayCompilerTyped()
**Lib\Arrays**

Works like the regular arrayCompiler but requires an additiona validator function to be passed in. This needs to be a simple **( (a)->bool )** callable, like 'is_string' or 'is_bool'


```diff
+ ( () -> array -> ( a|null ) ) -> ( a|null )|array[a]
```
```php 
<?php 
/**
 * Compiles an array if a value is passed.
 * Reutrns the array if nothing passed.
 *
 * @param array $inital Sets up the inner value.
 * @return callable
 * @annoation : ( () -> array -> ( a|null ) ) -> ( a|null )|array[a]
 */
function arrayCompilerTyped(callable $validator, array $inital = []): callable
{
    /**
     * @param mixed $value Adds value to inner array if value set, else reutrns.
     * @return callable|mixed Will reutrn a new callable if value passed, else contents.
     */
    return function ($value = null) use ($validator, $inital): callable|array
}

// Example
$arrayCompiler = Arr\arrayCompiler('is_string',['First']);
$arrayCompiler = $arrayCompiler('Second');
$arrayCompiler = $arrayCompiler('Third');
print_r($arrayCompiler()); // ['First', 'Second', 'Third']

// None of these values will be added
$arrayCompiler = $arrayCompiler(4);
$arrayCompiler = $arrayCompiler([5]);
$arrayCompiler = $arrayCompiler(true);
print_r($arrayCompiler()); // ['First', 'Second', 'Third']

```

# String Compilers
Like the Array compilers, these work by continously adding to the current to string. Really useful for passing a logger around your codebase as a variable until they are needed.

## stringCompiler()
**Lib\Strings**

Compiles a string from as many parts that are passed in.

```diff
+ ( string -> ( string ) ) -> ( string )|string
```
```php 
<?php 
/**
 * Creates a callable for compiling a string.
 *
 * @param string $initial
 * @return callable
 * @throws TypeError If not string or null passed.
 * @annoation : ( string -> ( string ) ) -> ( string )|string
 */
function stringCompiler(string $initial = ''): callable
{
    /**
     * @param string|null $value
     * @return callable|string
     */
    return function (?string $value = null) use ($initial): callable|string {
}

// Example
$stringCompiler = Str\stringCompiler('Start Log:');
$stringCompiler = $stringCompiler('Something happened. ');
$stringCompiler = $stringCompiler('Something Else happened.');

print_r($stringCompiler()); // 'Start Log:Something happened. Something Else happened.'


```