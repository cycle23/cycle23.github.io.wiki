Much more detail appears in the next learning section, [[Design Guidelines|https://github.com/Reactive-Extensions/RxJS/tree/master/doc/designguidelines]]

I like this bit on [[Concurrency|https://github.com/Reactive-Extensions/RxJS/tree/master/doc/designguidelines#43-consider-passing-a-specific-scheduler-to-concurrency-introducing-operators]]:

```
Rx.Observable.range(0, 90000, Rx.Scheduler.requestAnimationFrame)
  .subscribe(draw);
```

Uses window.requestAnimationFrame.