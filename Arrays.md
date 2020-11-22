| []()  |   |
|:------:|-------:|
| **Arrays** | [Home](Home) • [Arrays](Arrays) • [Strings](Strings) • [Numbers](Numbers) • [Composition](Composition) • [Comparisons](Comparisons) • [Function Index](Index) |

**Arrays** \> [Access](Arrays/Array_Access) : [Filter & Map](Arrays/Array_Filter_Map) : [Operations](Arrays/Array_Operations)
___


| Function                   | Section                                             |                                          Annotation |
| -------------------------- | ------------------------------------------------ | --------------------------------------------------:|
| **pushHead()**           | [Access](Arrays/Array_Access)                 |                      Array[A] -> ( B -> Array[B,A] ) |
| **pushTail()**           | [Access](Arrays/Array_Access)                 |                      Array[A] -> ( B -> Array[B,A] ) |
| **head()**           | [Access](Arrays/Array_Access)                 |                      Array[A] -> A⎮Null |
| **tail()**           | [Access](Arrays/Array_Access)                 |                      Array[A] -> A⎮Null |
| **toString()**           | [Access](Arrays/Array_Access)                 |                      String⎮Null -> ( Array[A] -> String ) |
| **filter()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                      ( A -> Bool ) -> ( Array[A⎮B] -> Array[A⎮Empty] ) |
| **filterOr()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                       ( ...(A -> Bool) ) -> ( Array[A⎮B] -> Array[A⎮Empty] ) |
| **filterAnd()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                      ( ...(A -> Bool) ) ->  ( Array[A⎮B] -> Array[A⎮Empty] ) |
| **filterFirst()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                      ( A -> Bool ) -> ( Array[A⎮B] -> A⎮Null ) |
| **filterLast()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                      ( A -> Bool ) -> ( Array[A⎮B] -> A⎮Null ) |
| **filterMap()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                      ( A -> Bool ) -> ( A -> B ) -> ( Array[A|B] -> [B|Empty] ) |
| **map()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                       ( A -> B ) -> ( Array[A] -> Array[B] ) |
| **mapKey()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                      ( A -> B ) -> ( Array[A] -> Array[A] ) |
| **mapWith()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                      ( A -> Array[B] ) -> ...B  -> ( Array[A] -> Array[AB] ) |
| **flatMap()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                      ( A -> B ) -> Int|Null  -> ( Array[][A] -> Array[B] ) |
| **groupBy()**           | [Operations](Arrays/Array_Operations)                 |                      ( A -> STRING ) -> ( Array[A] -> Array[A] ) |
| **chunk()**           | [Operations](Arrays/Array_Operations)                 |                      Int -> Bool  -> ( Array[A] -> Array[][A] ) |
| **xx()**           | [Operations](Arrays/Array_Operations)                 |                      xx |
| **xx()**           | [Operations](Arrays/Array_Operations)                 |                      xx |
| **xx()**           | [Operations](Arrays/Array_Operations)                 |                      xx |

chunk() : Int -> Bool  -> ( Array[A] -> Array[][A] )