I can get Audio to work fine with basic behaviors, see ios.html, but not within the context of Rx.js at this point.

Will need to focus on this a bit to find out what the real culprit could be. I believe it worked in the earliest revisions of all this.

Simple test shows all options work from basic touch event. The best in regard to responsiveness is jquery.mb.audio.

I also confirmed this works great on Chrome on Android.

So jquery.mb.audio seems to be the best all around, but not when using RxJS in combination. This may indicate they both tax the processor too much, or perhaps collide in some ways. Next work will be to dig into this conflict.

A very simple version of the app from 2014-12-15 in test.js around 5am works fine on Android but not iOS. And that is Android without wifi, so this is good as well.

Interference from RxJS or React vs. jquery.mb.audio could be the culprit. It could be interesting to try to create the same concept directly in RxJS now.
