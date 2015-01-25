[[QUnit|http://qunitjs.com/]]

Was extremely simple to get started with basic QUnit, moving on here to the use case with Observables.

One issue on the [[Testing|https://github.com/Reactive-Extensions/RxJS/blob/master/doc/gettingstarted/testing.md]] page for Rx is use of uppercase "Rx.Internals.isEqual", which should be "Rx.internals.toEqual".

Took me a little while to realize there is no connection between the onNext/* sequence and the subscribe/* sequence. They each just test the original observable two different ways. One shows the use of a scheduler to simulate ticks and expected values determined by when the system was subscribed, etc.

The second one uses the original input item and a series of subscribe/unsubscribe simulations at ticks and just makes sure our input shows those subscriptions.

We are only testing length here, not actual content.

I could not get the longStackTrace example to work. That may be specific to node?