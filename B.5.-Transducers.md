Observables can work with [[Transducers|https://github.com/Reactive-Extensions/RxJS/blob/master/doc/gettingstarted/transducers.md]], which is basically:

> A reducing function is just the kind of function you'd pass to reduce - it takes a result so far and a new input and returns the next result-so-far. In the context of transducers it's best to think about this most generally:

```
;;reducing function signature
whatever, input -> whatever
```

> and a [[transducer|http://blog.cognitect.com/blog/2014/8/6/transducers-are-coming]] is a function that takes one reducing function and returns another:

```
;;transducer signature
(whatever, input -> whatever) -> (whatever, input -> whatever)
```
