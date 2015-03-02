Use of [[Howler|http://howlerjs.com]] is simpler and is almost working on Chrome Beta on Android. Firefox did not work and with Chrome on 4G it is choppy.

May be due to RxJS interference or may just be due to size of audio / bandwidth.

With wifi, it seems to work fine.

On iPad, appears to work so far but need to make sure it is loaded fully first.

Shortening audio greatly and output as 8-bit 11k made difference, but still can tell choppiness.

Could this possibly be side effect of using https://?

In fact, it was SSL related on 4G.. took that requirement out, and works fine now, including Firefox on Android!

Took a bit longer and debugged the repeating issue by using the RxJS [[publish|https://github.com/Reactive-Extensions/RxJS/tree/master/doc/designguidelines#48-use-the-publish-operator-to-share-side-effects]] feature, and tested that two audio streams works on all platforms.

Kick ass.

[[Refactor Donkey|http://cycle23.github.io/refactor-donkey]] -- [[source code|https://github.com/cycle23/cycle23.github.io/tree/master/refactor-donkey]]

next thoughts - 
  * everytime coin goes off screen, speed up hater
  * everytime you get a coin, coin goes faster, and hater slows down to original
  * the faster hater is going when you get coin, the more points you get



