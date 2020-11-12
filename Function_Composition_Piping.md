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
{
    /**
     * @param mixed The value passed into the functions
     * @return mixed The final result.
     */
    return function ($e) use ($callables)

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

## composeSafe() : (...(a -> a)) -> ( a -> a )
**Lib\General**

Compared to **compose()**, **composeSafe()** does some basic 

```php 
<?php 
/**
 * @param callable ...$callables
 * @return callable
 * @annotaion: (...(a -> b)) -> ( a -> b )
 */
function compose(callable ...$callables): callable
{
    /**
     * @param mixed The value passed into the functions
     * @return mixed The final result.
     */
    return function ($e) use ($callables)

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

print $crazy('Anything really can be passed, you can even used in a array map.'); // "wELL IT HAD TO START SOMEWHERE, DIDNT IT? Anything really can be passed, you can even used in a array map.. HONESTLY THATS IT."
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