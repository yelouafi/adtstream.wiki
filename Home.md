### stream.map(f)
```map : ( Stream a, a -> b | Promise b ) -> Stream b```

stream.map(f) applies f to each occurrence on the input stream and returns a stream whose occurrences are the result of the mapping through `f`. 

If `f` is synchronous then the resulting occurrences will occur as soon as the sources occurrences occur.
If `f` is asynchronous (i.e. returns a Promise) then the resulting occurrences will occur as soon as:  
1. The returned promise is resolved  
2. The precedent occurrence has occurred (meaning out of order responses from promises will be properly sequenced)  

In case the returned promise is rejected the returned stream will abort with the rejection reason.

example: `Stream.seq([1,2,3], 20, 50).map( x => x * 2)` yields a sequence of elements [1,4,9] who will occur at the same time (well semantically) as the sources elements


### stream.mapError(f)
```mapError : (Stream a, anError -> Stream a) -> Stream a```

extends the lifetime of an aborted stream by another stream returned by the extender function `f`.

## stream.filter(f)
```filter : (Stream a, a -> aBool | Promise aBool) -> Stream a```

Filters the occurrences from the stream by the predicate `f`. Only occurrences satisfying the predicate will occur on the returned stream. As for `map`, the predicate maybe an asynchronous function, in which case the occurrences on the output stream will occur as soon as the promise returned by the predicate is resolved (preserving the order of the input stream). If the returned promise is rejected the output stream is aborted with the rejection reason.

## stream.length()
```length : Stream a -> Promise Number```

returns a promise holding the number of occurrences on the stream. The promise resolves as soon as the input stream ends. If the input stream aborts, the promise is rejected with abort error.

## stream.first()
```first : Stream a -> Promise a```

returns promise holding the first occurrence of the stream. The promise resolves as soon as the first occurrence appears in the input stream. If the input stream aborts, the promise is rejected with abort error. If the input stream is empty, the promise is rejected with the string 'Empty Stream'.

## stream.last()
```last : Stream a -> Promise a```

returns promise holding the last occurrence of the stream. The promise resolves as soon as the stream ends (which maybe later than the last occurrence). If the input stream aborts, the promise is rejected with abort error. If the input stream is empty, the promise is rejected with the string 'Empty Stream'.

## stream.at(index)
```at : ( Stream a, Number ) -> Promise a```

returns promise holding the occurrence at `index` position. The promise resolves as soon as the occurrence appears on the input stream. If the input stream aborts, the promise is rejected with abort error. If the input stream is empty or if `index` is greater than the number of occurrences in the stream, the promise is rejected with the string 'index too large'.

## stream.take(n)
```take : (Stream a, Number ) -> Stream a```

takes *at most* the `n` first occurrences in the stream. If the number of occurrences on the input stream is smaller than `n` the resulting stream will yields all the occurrences of the sources stream. The output stream aborts if the input stream aborts before reaching `n` occurrences.

## stream.takeWhile(p)
```takeWhile : (Stream a, a -> aBool | Promise aBool) -> Stream a```

Takes the first occurrences that satisfies the predicate `p`. If `p` returns a promise then the same rules mentioned in `filter` applies.

## stream.takeUntil(promise)
```takeUntil  : (Stream a, Promise) -> Stream a```

Takes occurrences from the input stream until `promise` completes. If `promise` is rejected the output stream aborts with the rejection reason.

## stream.skip(n)
```skip : (Stream a, n) -> Stream a```

skips at most the first `n` occurrences from the input stream. In case of the input stream ends (resp. aborts) too soon (i.e. before reaching `n` occurrences) then the output stream will be empty (resp. aborts without any occurrence).

## stream.takeWhile(p)
```skipWhile : (Stream a, a -> aBool | Promise aBool) -> Stream a```

Skips the first occurrences that satisfies the predicate `p`. If `p` returns a promise then the same rules mentioned in `filter` and `takeWhile` applies. 

## stream.skipUntil(promise)
```skipUntil  : (Stream a, Promise) -> Stream a```

Skips occurrences from the input stream until `promise` completes. If `promise` is rejected the output stream aborts with the rejection reason.

## stream.span(p)
```span : (Stream a, a -> aBool | Promise aBool) -> [Stream a, Stream a]```

splits the input stream into 2 streams, the first yields the first occurrence that satisfies `p` and the second yields the remaining occurrences. `stream.span(p)` is equivalent to `[stream.takeWhile(p), stream.skipWhile(p)]`.

## stream.break(p)
```break : (Stream a, a -> aBool | Promise aBool) -> [Stream a, Stream a]```

Similar to `span` but the first stream yields occurrences that do not satisfy `p`. `stream.break(p)` is similar to `stream.span( x => !p(x) )`

## stream.groupBy(p)
```groupBy : (Stream a, (a, a) -> aBool | Promise aBool) -> Stream (Stream a)```

returns a *stream of streams*. The nested sub-streams groups adjacent (i.e. successive) occurrences that satisfies the predicate `p`.

## stream.group()
```group : Stream a -> Stream (Stream a)```

Same as `stream.group( (x,y) => x === y )`.

## stream.chunkBy(p)
```chunkBy : (Stream a, a -> [Stream a, a | Promise a]) => Stream a```

## stream.reduce(f, [seed])
```reduce : ( Stream a, (b, a) -> b | Promise b, b | Promise b ) -> Promise b```

## stream.scan(f, [seed])
```scan : ( Stream a, (b, a) -> b | Promise b, b | Promise b ) -> Stream b```

## stream.toArray()
```toArray : Stream a -> Promise [a]```

## stream.all(p)
```all : ( Stream a, a -> aBool | Promise aBool ) => Promise Boolean```

## stream.any(p)
```any : ( Stream a, a -> aBool | Promise aBool ) -> Promise Boolean```

## stream.join([sep = ', '])
```join : ( Stream a, a) => Promise a```

## stream.concat(stream2)
```concat : (Stream a, Stream a) -> Stream a```

## stream.merge(stream2)
```merge : (Stream a, Stream a) -> Stream a```

## stream.zip(stream2)
```zip : (Stream a, Stream b) -> Stream [a,b]```

## stream.relay(stream2)
```relay : (Stream a, Stream a) -> Stream a```

## stream.flatten(f)
```flatten : ( Stream (Stream a), (Stream a, Stream a) -> Stream a ) -> Stream a```

## stream.concatAll()
```concatAll : Stream (Stream a) -> Stream a```

## stream.mergeAll()
```mergeAll : Stream (Stream a) -> Stream a```

## stream.relayAll()
```relayAll : Stream (Stream a) -> Stream a```

## stream.zipAll()
```zipAll : Stream (Stream a) -> Stream a```

## stream.concatMap(f)
```concatMap : (Stream a, a -> Stream b) -> Stream a```

## stream.mergeMap(f)
```mergeMap : (Stream a, a -> Stream b) -> Stream a```

## stream.relayMap(f)
```relayMap : (Stream a, a -> Stream b) -> Stream a```

## stream.zipMap(f)
```zipMap : (Stream a, a -> Stream b) -> Stream a```

## stream.debounce(eventGen)
```debounce : (Stream a, () -> Promise) -> Stream a```

## stream.throttle(eventGen)
```throttle : (Stream a, () -> Promise) -> Stream a```

## stream.forEach((onNext, [onError=noop], [onComplete=noop])
```forEach : (Stream a, a -> (), a -> (), a -> ()) -> ()```

## stream.log(prefix)
```log : (Stream a, String) -> ()```