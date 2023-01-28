## UNDER CONSTRUCTION

Arrays
* [pushHead](Functions/Arrays/Functions--Arrays--pushHead.md)



*******
# OLD 



| []()  |   |
|:------:|-------:|
| **FunctionConstructors** | [Home](Home) • [Arrays](Arrays) • [Strings](Strings) • [Numbers](Numbers) • [Composition](Composition) • [Comparisons](Comparisons) • [Function Index](Index) |

This is a libary of functions to make doing Functional operations with the standard PHP libray a little easier. Aside from the collection of "Partial Applicaion" wrappers to the standard libray, we have some helper functions too. 

Most of the functions in the libary can eithe be used to create a function, or can themselves be used as directly callable fucntions, by using currying.

Before reading the rest of these docs, have a quicl look at our [annoations page](Annotations), if you are not familiar with **Elm-esq Type Annotations**

```php 
<?php 
$names = ["James Smith", "Betty Jones", "Sam Power", "Rebecca Smith"];
$smiths = array_filter($names, Str\contains('Smith'));
print_r($smiths); //  ["James Smith", "Rebecca Smith"]

// Creating a custom filter function, using filterOr
$isSmithOrJones = Arr\filterOr(Str\contains('Smith'), Str\contains('Jones'))
$smithOrJones = $isSmithOrJones($names);
print_r($smithOrJones); //  ["James Smith", "Betty Jones", "Rebecca Smith"]

// You can also call this directly using currying (not a suggested formatting)
$smithOrJones = 
    Arr\filterOr
    ( Str\contains('Smith')
    , Str\contains('Jones')
    )
    ($names);
print_r($smithOrJones); //  ["James Smith", "Betty Jones", "Rebecca Smith"] 

```
## Pages
* [Annoations](Annotations)
* [Compilers](Compilers)
* [Composition & Piping](Function_Composition_Piping)
* [Array | Access](Array--Access)
* [Array | Filter/Map](Array--Filter_Map)
* [Array | Operations](Array--Operations)
* [Strings](Strings)
* [Strings | Formatting](Strings/Formatting)
* [Strings | Contains/Replace](Strings/Contains_Replace) 
* [Strings | Split & Concatinate](Strings/Split_Concatinate)
* [Strings | Sub Strings](Strings/Sub_Strings)