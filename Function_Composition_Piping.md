# Composition & Piping

The biggest power of using simple, pure and partial application, is composition and piping. This allows us to build complex functions, from simple building blocks.

The general libray contains a couple of functions which can be used to compose functions which are expressive and highly reusable.

There are 3 compose functions, which can be used to create either loose, dynamic typed functions or stricter, more pure functions. 

___
## compose() : (...(a -> b)) -> ( a -> b )
**Lib\General**

When using just compose(), there is no checks made of the values being passed through the final function. This can cause problems if you are thrown a null or unexpected type from one of the inner functions. 

```php 
<?php 
/**
 * @param callable ...$callables
 * @return callable
 * @annotaion: (...(a -> b)) -> ( a -> b )
 */
function compose(callable ...$callables): callable
    /**
     * @param mixed The value passed into the functions
     * @return mixed The final result.
     */
    return function (mixed $e) use ($callables): mixed

```
**Examples**

We will create a function that appends and prepends a string with some *words*. Then makes it all uppercase and finally makes the first letter lower case. 

```php 
<?php 
$crazy = F\compose
    ( Str\append(' Honestly thats it.')
    , Str\prepend('Well it had to start somewhere, didnt it? ')
    , 'strtoupper'
    , 'lcfirst'
    );

// Then we can call it
print $crazy('HeLlO'); // "wELL IT HAD TO START SOMEWHERE, DIDNT IT? HELLO. HONESTLY THATS IT."

print $crazy('Anything really can be passed, you can even used in a array map.'); 
// "wELL IT HAD TO START SOMEWHERE, DIDNT IT? Anything really can be passed, you can even used in a array map.. HONESTLY THATS IT."
```
In this example we can turn any string|int|float into a 2 decimal point string (uses number_format), prepend the £ symbol and then wrap into a span. 

Rather than using the prepend function again, we have substituted for an line, arrow function. This can also be done with the regular anonymous function too.

```php 
<?php 
$formatPrice = F\compose
    ( Str\decimialNumber()
    , fn($e) => "£{$e}" // Str\prepend('£')
    , Str\tagWrap('span class="formatted_price"', 'span')
    );

print $formatPrice(12.1); // <span class="formatted_price>£12.10</span>
print $formatPrice("125"); // <span class="formatted_price>£125.00</span>
print $formatPrice(9.99999999999999999); // <span class="formatted_price>£10.00</span>

```
The other beauty of composing functions, we can use our own created function as parts of even bigger functions. We can use the **property** functions, to get values from arrays and objects, so we can even extract a value from and then format as a price.

```php 
<?php 
$getProductPrice = F\compose
    ( [Product::class, 'find'] // Returns Product class
    , F\getProperty('price') // returns the value from the price property (or magic method)
    , $formatPrice // returns the price formatted as above.
    );

$priceHtml = $getProductPrice($productId);
```
*Of course this assumes that your product does exist and that the value returned from price is either a string|int|float.*
___
## composeSafe() : (...(a -> a)) -> ( a -> a )
**Lib\General**

Compared to **compose()**, **composeSafe()** does some basic type checking. If any function in the chain returns as null, all the remaining functions are skipped and null is returned at the end. While this wont prevent type mismatches, it should catch most issues, especially when working purely with strings or numbers.

```php 
<?php 
/**
 * @param callable ...$callables
 * @return callable
 * @annotaion: ( ...( a -> a ) ) -> ( a -> a )
 */
function composeSafe(callable ...$callables): callable
{
    /**
     * @param mixed The value passed into the functions
     * @return mixed|null The final result or null.
     */
    return function (mixed $e) use ($callables): mixed {

```
**Examples**

Using the intial function that messed with a string, we will add in one which returns null.

```php 
<?php 
$crazySafe = F\composeSafe
    ( Str\append(' Honestly thats it.')
    , F\always(null) // This always returns null (or any other value we set to it).
    , Str\prepend('Well it had to start somewhere, didnt it? ')
    , 'strtoupper'
    , 'lcfirst'
    );

// If we created the above with composeSafe
print $crazySafe('HeLlO'); // null

// But if we just use compose
print $crazy('HeLlO');//TypeError: Argument 1 passed to ..Strings\{closure}() must be of the type string, null given

```
While it doesnt help with type mismatches, it does make some operations a little safer. Although you can catch errors with just compose()

___
## composeTypeSafe() : ( ( b -> bool ) -> ...( a -> a ) ) -> ( a -> a )
**Lib\General**

**composeTypeSafe()** adds an additional layer to the type checking, by allowing you to pass a validation function. This validation function is run after passing the value through each function in the chain. If it fails the validaion function, the chain call will be aborted and null returned. 

While this srict checking makes your code feel safer, it does restrict the flexibilty as the ones above. For string and numerical operations, it is ideal for more general use cases, its best to use the above.

```php 
<?php 
/**
 * @param callable $validator The validation function (b -> bool)
 * @param callable ...$callables The functions to execute (a -> a)
 * @return callable
 * @annotaion: ( ( b -> bool ) -> ...( a -> a ) ) -> ( a -> a )
 */
function composeTypeSafe(callable $validator, callable ...$callables): callable
{
    /**
     * @param mixed $e The value being passed through the functions.
     * @return mixed The final result.
     */
    return function ($e) use ($validator, $callables)

```
**Examples**

Here we can ensure that our function will only every work with and return a integer, if anything attempts to return anything else, it will just bail and return null.

```php 
<?php 
$someMaths = F\composeTypeSafe
    ( 'is_int'
    , Num\sumInt(12) // Add 12
    , Num\multiplyInt(4) // Times 4
    , Num\subtractInt(7) // Subtract 7
    );

// We can then use this function like so.
print $someMaths(7); // 69 (7 + 12 = 19, 19 * 4 = 76, 76 - 7 = 69!)

print $someMaths(7.5); // Null as float not int.

```
Obviously this makes it harder at times to compose complex funtions where we are extracting values from objects and manipulating them, it does allow for very safe mathmatical and string based operations.

___
## pipe() : (...(a -> b)) -> ( a -> b )
**Lib\General**

This acts as an alias for compose() and does nothing different, but sometimes makes more syntacitcal sense, depending on how you are using the function. All the example above, we created a function and use it later. Thanks to currying we can do all this in one go, which is more akin to piping than functional composition (even though the process is very similar).

The standard pipe works left to right or top to bottom, depending how you strucuture it.
```php 
<?php 
print F\pipe( Num\sumInt(12), Num\multiplyInt(4), Num\subtractInt(7))(7);
// Like above this would print 69 to the screen. 
```

___
## pipeR() : (...( a -> b )) -> ( a -> b )
**Lib\General**

pipeR() may seem a little odd if you have no worked with functional languages before, but in essense what it does is reverse the flow of the passed functions. So they read right to left or bottom to top.

Using the example (again) from above, we would write this as 
```php 
<?php 
print F\pipeR
    ( Num\subtractInt(7)
    , Num\multiplyInt(4)
    , Num\sumInt(12)
    )(7); // = 69


// It may seem odd, but would allow third(second(first())) to be written as 
F\pipeR('third','second','first');
// Or
F\pipe('first', 'second', 'third');
```
