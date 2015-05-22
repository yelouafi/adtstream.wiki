```map : ( Stream a, a -> b | Promise b ) => Stream b```

```const : (Stream a, b) -> Stream b```

```mapError : (Stream a, anError -> Stream a) => Stream a```

```filter : (Stream a, a -> aBool | Promise aBool) => Stream a```

```length : Stream a => Promise Number```

```first : Stream a => Promise a```

```last : Stream a => Promise a```

```at : ( Stream a, Number ) => Promise a```

```take : (Stream a, Number ) => Stream a```

```takeWile : (Stream a, a -> aBool | Promise aBool) => Stream a```

```takeUntil  : (Stream a, Promise) => Stream a```

```skip : (Stream a, n) => Stream a```

```skipWhile : (Stream a, a -> aBool | Promise aBool) => Stream a```

```skipUntil  : (Stream a, Promise) => Stream a```

```span : (Stream a, a -> aBool | Promise aBool) -> [Stream a, Stream a]```

```break : (Stream a, a -> aBool | Promise aBool) -> [Stream a, Stream a]```

```groupBy : (Stream a, (a, a) -> aBool | Promise aBool) => Stream (Stream a)```

```group : Stream a => Stream (Stream a)```

```chunkBy : (Stream a, a -> [Stream a, a | Promise a]) => Stream a```

```reduce : ( Stream a, (b, a) -> b | Promise b, b | Promise b ) => Promise b```

```scan : ( Stream a, (b, a) -> b | Promise b, b | Promise b ) => Stream b```

```toArray : Stream a -> Promise [a]```

```all : ( Stream a, a -> aBool | Promise aBool ) => Promise Boolean```

```any : ( Stream a, a -> aBool | Promise aBool ) => Promise Boolean```

```join : ( Stream a, a) => Promise a```

```concat : (Stream a, Stream a) => Stream a```

```merge : (Stream a, Stream a) => Stream a```

```mergeAll : [Stream a] -> Stream a```

```flatten : Stream (Stream a) => Stream a```

```flatMap : (Stream a, a -> Stream b) => Stream b```

```zip : (Stream a, Stream b) => Stream [a,b]```

```zipWith : (Stream a, Stream b, (a, b) -> c | Promise c) => Stream c```

```zipAll : [Stream a] => Stream [a]```

```debounce : (Stream a, () => Promise) => Stream a```

```throttle : (Stream a, () => Promise) => Stream a```

```forEach : (Stream a, a -> (), a -> (), a -> ()) -> ()```

```log : (Stream a, String) -> ()```
