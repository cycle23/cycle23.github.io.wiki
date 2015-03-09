* [[Reviewing Examples|F.1.-Reviewing-Examples-for-Principles]]
* [[Event Emitters and hasOwnProperty|F.2.-Event-Emitters-and-hasOwnProperty]]
* [[Canvas Paint Multiplier|F.3.-Canvas-Paint-Multiplier]]
* [[Alphabet Invasion|F.4.-Alphabet-Invasion]]
* [[Worzone|F.5.-Worzone]]

Much more detail appears in the next learning section, [[Design Guidelines|https://github.com/Reactive-Extensions/RxJS/tree/master/doc/designguidelines]]

# Concurrency
I like this bit on [[Concurrency|https://github.com/Reactive-Extensions/RxJS/tree/master/doc/designguidelines#43-consider-passing-a-specific-scheduler-to-concurrency-introducing-operators]]:

```
Rx.Observable.range(0, 90000, Rx.Scheduler.requestAnimationFrame)
  .subscribe(draw);
```

Uses window.requestAnimationFrame.

# Do and Tap

Also, use of [[do and tap|https://github.com/Reactive-Extensions/RxJS/tree/master/doc/designguidelines#46-make-side-effects-explicit-using-the-dotap-operator]]:

```
doOnNext/tapOnNext, doOnError/tapOnError,doOnCompleted/tapOnCompleted
```

# Publish and Share

As well as the following section on [[using publish to share subscriptions|https://github.com/Reactive-Extensions/RxJS/tree/master/doc/designguidelines#48-use-the-publish-operator-to-share-side-effects]] to avoid firing multiple side effects.

# Custom Operators, Exceptions, Monads

The section about defining custom operators starts to get to some deeper matters and are applicable to a recent discussion about when and how to handle exceptions in Play / Akka code in my work situation. 

From: [[Protect Calls to User Code..|https://github.com/Reactive-Extensions/RxJS/tree/master/doc/designguidelines#53-protect-calls-to-user-code-from-within-an-operator]]:

> **Sample**

```
Rx.Observable.prototype.map = function (selector, thisArg) {
  var source = this;
  return Rx.Observable.create(function (observer) {
    var idx = 0;
    return source.subscribe(
      function (x) {
        var result;
        try {
          result = selector.call(thisArg, x, idx++, source);
        } catch (e) {
          observer.onError(e);
          return;
        }

        observer.onNext(result);
      },
      observer.onError.bind(observer),
      observer.onCompleted.bind(observer)
    );
  })
};
```
> This sample invokes a selector function which is user code. It catches any exception resulting from this call and transfers the exception to the subscribed observer instance through the onError call.

> **When to ignore this guideline**

> Ignore this guideline for calls to user code that are made before creating the observable sequence (outside of the Observable.create call). These calls are on the current execution context and are allowed to follow normal control flow.

> **Note**: do not protect calls to subscribe, dispose, onNext, onError and onCompleted methods. These calls are on the _edge of the monad_. Calling the onError method from these places will lead to unexpected behavior.

Sequel idea -- **[[Gleaming the Cube|http://en.wikipedia.org/wiki/Gleaming_the_Cube]] 2: Edge of the Monad**

# [[Avoid introducing Concurrency|https://github.com/Reactive-Extensions/RxJS/tree/master/doc/designguidelines#59-avoid-introducing-concurrency]]

> This includes not using such mechanisms as setTimeout, setImmediate, requestAnimationFrame, process.nextTick, etc which should be avoided directly in your code, and instead be wrapped by a Scheduler class.

# [[Recursion Scheduler or Infinite Loop Generator|https://github.com/Reactive-Extensions/RxJS/tree/master/doc/designguidelines#512-avoid-deep-stacks-caused-by-recursion-in-operators]]

scheduleRecursive can be used or:

```
Rx.Observable.repeat = function (value) {
  return Rx.Observable.from(
    function* () {
      while(true) { yield value; }
    }());
};
```



