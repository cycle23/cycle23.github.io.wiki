[[Schedulers|https://github.com/Reactive-Extensions/RxJS/blob/master/doc/gettingstarted/schedulers.md]] covers the ground related to the set of different default Schedulers and use of onObserve to alter the default execution context.

Three basics:
 - immediate
 - current context after this action completes
 - dispatch timeout (setTimeout)
 
There is a virtual timer that can be used for [[testing|https://github.com/Reactive-Extensions/RxJS/blob/master/doc/gettingstarted/testing.md]]

