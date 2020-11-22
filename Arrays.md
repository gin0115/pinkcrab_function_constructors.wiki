| []()  |   |
|:------:|-------:|
| **Arrays** | [Home](Home) • [Arrays](Arrays) • [Strings](Strings) • [Numbers](Numbers) • [Composition](Composition) • [Comparisons](Comparisons) • [Function Index](Index) |

**Arrays** \> [Access](Arrays/Array_Access) : [Filter & Map](Arrays/Array_Filter_Map) : [Operations](Arrays/Array_Operations)
___


| Function                   | Section                                             |                                          Annotation |
| -------------------------- | ------------------------------------------------ | --------------------------------------------------:|
| **chunk()**           | [Operations](Arrays/Array_Operations)                 |                      Int -> Bool  -> ( Array[A] -> Array[][A] ) |
| **column()**           | [Operations](Arrays/Array_Operations)                 |                      String -> String|Null -> ( Array[AB] -> Array[A] ) |
| **filter()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                      ( A -> Bool ) -> ( Array[A⎮B] -> Array[A⎮Empty] ) |
| **filterAnd()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                      ( ...(A -> Bool) ) ->  ( Array[A⎮B] -> Array[A⎮Empty] ) |
| **filterFirst()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                      ( A -> Bool ) -> ( Array[A⎮B] -> A⎮Null ) |
| **filterLast()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                      ( A -> Bool ) -> ( Array[A⎮B] -> A⎮Null ) |
| **filterMap()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                      ( A -> Bool ) -> ( A -> B ) -> ( Array[AB] -> [B|Empty] ) |
| **filterOr()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                       ( ...(A -> Bool) ) -> ( Array[A⎮B] -> Array[A⎮Empty] ) |
| **flatMap()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                      ( A -> B ) -> Int|Null  -> ( Array[][A] -> Array[B] ) |
| **flattenByN()**           | [Operations](Arrays/Array_Operations)                 |                      Int|Null  -> ( Array[][A] -> Array[A] ) |
| **groupBy()**           | [Operations](Arrays/Array_Operations)                 |                      ( A -> STRING ) -> ( Array[A] -> Array[A] ) |
| **head()**           | [Access](Arrays/Array_Access)                 |                      Array[A] -> A⎮Null |
| **map()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                       ( A -> B ) -> ( Array[A] -> Array[B] ) |
| **mapKey()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                      ( A -> B ) -> ( Array[A] -> Array[A] ) |
| **mapWith()**           | [Filter & Map](Arrays/Array_Filter_Map)                 |                      ( A -> Array[B] ) -> ...B  -> ( Array[A] -> Array[A⎮B] ) |
| **partition()**           | [Operations](Arrays/Array_Operations)                 |                      ( A|B -> Bool ) -> ( Array[A|B] -> Array[Array[A][B]] ) |
| **pushHead()**           | [Access](Arrays/Array_Access)                 |                      Array[A] -> ( B -> Array[B,A] ) |
| **pushTail()**           | [Access](Arrays/Array_Access)                 |                      Array[A] -> ( B -> Array[B,A] ) |
| **replace()**           | [Operations](Arrays/Array_Operations)                 |                      ...Array[B] -> ( Array[A] -> Array[A⎮B] ) |
| **replaceRecursive()**           | [Operations](Arrays/Array_Operations)                 |                      ...Array[B] -> ( Array[A] -> Array[A⎮B] ) |
| **sumWhere()**           | [Operations](Arrays/Array_Operations)                 |                      ( A -> Int|Float ) -> ( Array[A] -> Int|Float ) |
| **tail()**           | [Access](Arrays/Array_Access)                 |                      Array[A] -> A⎮Null |
| **toJson()**           | [Access](Arrays/Array_Access)                 |                      Int -> Int -> ( A -> String ) |
| **toObject()**           | [Access](Arrays/Array_Access)                 |                      A -> ( Array[B] -> A[B] ) |
| **toString()**           | [Access](Arrays/Array_Access)                 |                      String⎮Null -> ( Array[A] -> String ) |
