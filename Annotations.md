| []()  |   |
|:------:|-------:|
| **Annotations** | :: [Home](Home) :: [Arrays](Arrays) :: [Strings](Strings) :: [Numbers](Numbers) :: [Composition](Composition) :: [Comparisons](Comparisons) :: [Function Index](Index) :: |
Throughout the docs and the codebase we use elm/ml style annotaions. These should hopefully make it easier for you to see how the functions can all fit together.

On the whole they are pretty straight forward, they just take a little getting used to.
___
> Int -> Int 

This is pretty simple annotation, what we have here is a function that takes an Int and returns an int. Coulbe Int -> String, this would take a Int and return a string.

```php
<?php
// Adds 5 to a passed number.
function addFive(int $num):int {
    return $num + 5;
}

print addFive(5); // 10
```
___
> Int -> ( Int -> String ) 

In this example, we have a function which we pass in an Int and it returns a fucntion (the brackets denote function). The function returned would take an Int and return a String.

```php
<?php
// Returns a function which adds points to pre defined base and returns as a string appended wtih pts.
function addAmountAsPoints(int $amount):callable {
    return function(int $points) use ($amount): string{
        return strval($points + $amount) . 'pts';
    }
}

$addTenPoints = addAmountAsPoints(10); // This created the fucntion.
print $addTenPoints(1); // 11pts
print $addTenPoints(63); // 73pts
```
___
> Int -> String -> Bool -> ( String -> String ) 

Like above here we have a function which takes 3 parameters (Int, String, Bool) and return a function which takes a string and return a string. The Str\wordWrap() function does this.
```php
<?php
function wordWrap(int $width, string $break = "\n", bool $cut = false): callable
{
    return function (string $string) use ($width, $break, $cut): string {
        return \wordwrap($string, $width, $break, $cut);
    };
}

$lineLimit60 = Str\wordWrap(60, '</br>', true ); 
print $lineLimit60('This this some long peice of text we are splitting after every 60 chars with a br tag.');
// This this some long peice of text we are splitting after</br>every 60 chars with a br tag.
```
___
> ( Int|Float -> Int|Float ) -> ( Int|Float -> String )

What we have here is a funtion that takes a function as a parmeter and returns another function. The function we pass in must take a single Int and return an Int, the function we get back will then take and Int and return a string.

```php
<?php

// This function reutrns a function which is preloaded with some matmatical operation.
// The function we pass to doMathsAsString holds all the logic, the function it returns
// will allow you to pass in a value to be operated on.
function doMathsAsString(callable $mathsThing): callable
{
    return function (float $modifier) use ($mathsThing): string {
        return strval($mathsThing($modifier));
    };
}

```
We can then pass various other functions into doMathsAsString() and have the result cast to a string. So long as our function matches the type singature **( Int|Float -> Int|Float )**

```php
<?php

// Double a number, add vat (20%) and round to 2 decimal places.
$doubleItPlusVAT = fn(float $amount): float  => round(($amount * 2.4), 2);

//  Half a number, add vat (20%) and round to 2 decimal places.
$halfItPlusVat = F\compose(Num\divideBy(2),Num\multiply(1.2),Num\round(2));


// We can then mix either fo the 2 functions above with doMathsAsString to create our new functions.

$regularPriceAsString = doMathsAsString($doubleItPlugVat);
$clearancePriceAsString = doMathsAsString($halfItPlusVat);

// We can then call these functions.
print $regularPriceAsString(10.00); // '24.00'
print $regularPriceAsString(12.45); // '29.88'

print $clearancePriceAsString(45.96); // '29.88'
print $clearancePriceAsString(17.08); // '10.25'

// We could pass round() as it fits the type signature (Int|Float -> Int|Float)
$roundIt = doMathsAsString(Num\round(2));
print $roundIt(2.33333); // '2.33'
```
