After seeing some of the principles here and reviewing the code, it's clear to see how the side effects of audio and alerts and such are unpredictable in many cases, and why behaviors are duplicated.

It's not completely clear to me when and why the [[scan|https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/scan.md]]/[[zipArray|https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/ziparray.md]] method for the streams would be appropriate, but looking at a couple of the game examples, at least the [[Worzone|https://github.com/Reactive-Extensions/RxJS/tree/master/examples/worzone]] in particular, shows more heavy usage of some of the [[principles|F.-RxJS-Design-Principles]] described earlier.

In addition to the examples, some of the other pages from the general [[RxJS Doc|https://github.com/Reactive-Extensions/RxJS/tree/master/doc]] seem useful at this stage.

Here's the list of next stuff:
* [[Event Emitters|https://github.com/Reactive-Extensions/RxJS/blob/master/doc/howdoi/eventemitter.md]]
* [[Canvas Paint|https://github.com/Reactive-Extensions/RxJS/blob/master/examples/canvaspaint/canvaspaint.js]]
* [[Alphabet Invasion|https://github.com/Reactive-Extensions/RxJS/blob/master/examples/alphabetinvasion/alphabetinvasion.js]]
* [[Worzone|https://github.com/Reactive-Extensions/RxJS/tree/master/examples/worzone]]

The Event Emitters example makes use of [[hasOwnProperty|https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/hasOwnProperty]] and does so using an anonymous function definition to be as general as possible (see later in that definition).
