# Compilers

We have a range of functions which can be used to compile arrays, string, accumulators and more. All of the compilers are immutable, so can be passed around as variables without worrying about side effects.

# Array Compilers
These all work on the same premise, you start by inserting your initial value. You can then either add a new element or recall the current contents.
If nothing OR null is passed into the callable, it will return the contents. False is treated as false and doesn't return the contents.

## arrayCompiler() : ( array -> ( a|null ) ) -> ( a|null )|array[a]
**Lib\Arrays**

Can be used with values of any type, apart from null.

```php 
<?php 
/**
 * Compiles an array if a value is passed.
 * Returns the array if nothing passed.
 *
 * @param array $initial Sets up the inner value.
 * @return callable
 * @annotation : ( array -> ( a|null ) ) -> ( a|null )|array[a]
 */
function arrayCompiler(array $initial = []): callable
{
    /**
     * @param mixed $value Adds value to inner array if value set, else returns.
     * @return callable|mixed Will return a new callable if value passed, else contents.
     */
    return function ($value = null) use ($initial): callable|array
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

## arrayCompilerTyped() : ( ( a -> bool ) -> array -> ( a|null ) ) -> ( a|null )|array[a]
**Lib\Arrays**

Works like the regular arrayCompiler but requires an additions validator function to be passed in. This needs to be a simple **( (a)->bool )** callable, like 'is_string' or 'is_bool'

```php 
<?php 
/**
 * Compiles an array if a value is passed.
 * Returns the array if nothing passed.
 *
 * @param array $inital Sets up the inner value.
 * @return callable
 * @annotation : ( ( a -> bool ) -> array -> ( a|null ) ) -> ( a|null )|array[a]
 */
function arrayCompilerTyped(callable $validator, array $initial = []): callable
{
    /**
     * @param mixed $value Adds value to inner array if value set, else returns.
     * @return callable|mixed Will return a new callable if value passed, else contents.
     */
    return function ($value = null) use ($validator, $initial): callable|array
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
Like the Array compilers, these work by continuously adding to the current to string. Really useful for passing a logger around your codebase as a variable until they are needed.

## stringCompiler() : ( string -> ( string ) ) -> ( string )|string
**Lib\Strings**

Compiles a string from as many parts that are passed in.

```php 
<?php 
/**
 * Creates a callable for compiling a string.
 *
 * @param string $initial
 * @return callable
 * @throws TypeError If not string or null passed.
 * @annotation : ( string -> ( string ) ) -> ( string )|string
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


# Numeric Accumulators
If you need to accumulate a numbers, these will allow you an immutable accumulator that you can pass around and callout its values at any times. The accumulators all come in Int and Float types.

## accumulatorInt() : ( int -> ( int ) ) -> ( int )|int
**Lib\Numbers**

Adds the passed value and returns a callable holding the new total. Like the above compilers, passing nothing or null, will out the existing total.

This will throw a TypeError if a none INT or Null value is passed.

```php 
<?php 
/** 
 * Used to accumulate integers
 *
 * @param int $initial
 * @return callable
 * @throws TypeError If not int or null passed.
 * @annotation : ( int -> ( int ) ) -> ( int )|int
 */
function accumulatorInt(int $initial = 0): callable
{
    /**
     * @param int|null $value
     * @return callable|int
     */
}

// Example
$numAccumulartor = Num\accumulatorInt(0);
$numAccumulartor = $numAccumulartor(1);
$numAccumulartor = $numAccumulartor(2);

print_r($numAccumulartor()); // 3
```

## accumulatorFloat() : ( float -> ( float ) ) -> ( float )|float
**Lib\Numbers**

Like the accumulatorInt() but for floats only.

This will throw a TypeError if a none FLOAT or Null value is passed.

```php 
<?php 
/** 
 * Used to accumulate floats
 *
 * @param float $initial
 * @return callable
 * @throws TypeError If not float or null passed.
 * @annotation : ( float -> ( float ) ) -> ( float )|float
 */
function accumulatorFloat(float $initial = 0): callable
{
    /**
     * @param float|null $value
     * @return callable|float
     */
    return function (?float $value = null) use ($initial) {
        if ($value) {
            $initial += $value;
        }
        return $value ? accumulatorFloat($initial) : $initial;
}

// Example
$floatAccumulator = Num\accumulatorInt(0.5);
$floatAccumulator = $floatAccumulator(1.3);
$floatAccumulator = $floatAccumulator(2.7);
$floatAccumulator = $floatAccumulator(-1.5);

print_r($floatAccumulator()); // 3
```