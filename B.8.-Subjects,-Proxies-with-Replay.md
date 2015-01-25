The [[Subjects|https://github.com/Reactive-Extensions/RxJS/blob/master/doc/gettingstarted/subjects.md]] class can be used to create an object that is both an Observable and an Observer. This can be used as a proxy of that will broadcast from one event subscription out to multiple subscribers.

There are 3 other subclasses detailed in the link above:
 - ReplaySubject: This buffers all messages received and will push them out to any new subscriber from the start (limits?)
 - BehaviorSubject: Will broadcast the last message to any new subscribers and is initialized with a default value
 - AsyncSubject: Broadcasts the last message ever received to any new subscribers, but only upon completion. 


