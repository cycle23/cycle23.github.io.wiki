The [[Event Emitters|https://github.com/Reactive-Extensions/RxJS/blob/master/doc/howdoi/eventemitter.md]] example makes use of [[hasOwnProperty|https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/hasOwnProperty]] and does so using an anonymous function definition to be as general as possible (see later in that definition).

A deeper explanation for this shows up in this [[StackOverflow hasOwnProperty article|http://stackoverflow.com/questions/12017693/why-use-object-prototype-hasownproperty-callmyobj-prop-instead-of-myobj-hasow]]. 

The idea in the event emitters example appears to be to make sure dispose is not called for all properties down an inheritance chain, just the immediate items.

