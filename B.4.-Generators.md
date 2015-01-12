The [[generators|https://github.com/Reactive-Extensions/RxJS/blob/master/doc/gettingstarted/generators.md]] section with function* was interesting. Makes sense to me right up until the end. I can't make sense out of this at all:

> That's just the beginning, as there are several operators such as concatMap/selectConcat and flatMap/selectMany > which take iterables as an argument so that we can further enable composition. For example, we could project 
> using generators from a flatMap operation.

```
var source = Rx.Observable.of(1,2,3)
  .flatMap(
    function (x, i) { return function* () { yield x; yield i; }(); },
    function (x, y, i1, i2) { return x + y + i1 + i2; }
  );

var subscription = source.subscribe(
  function (x) {
    console.log('Next: %s', x);
  },
  function (err) {
    console.log('Error: %s', err);
  },
  function () {
    console.log('Completed');
  });

// => Next: 2
// => Next: 2
// => Next: 5
// => Next: 5
// => Next: 8
// => Next: 8
// => Completed
```

The use of x/y/i makes me think of fractal generators, but the point of the execution and the results aren't making sense. I'll just move on for now but either this is just a typo or me really not getting it.