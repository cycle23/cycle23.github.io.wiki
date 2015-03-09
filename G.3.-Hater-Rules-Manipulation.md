Modified as per the ideas when Howler was ported in:

  * everytime coin goes off screen, speed up hater, reset coin to original speed
  * everytime you get a coin, coin goes faster, and hater slows down to original
  * the faster hater is going when you get coin, the more points you get

Next steps could include now a display of the value of the coin as well as the hater speed factor, and inclusion of a timer, lives, and a high score cookie.

After some of the recent refactor, notice a couple of issues: 
 * Firefox is crashing on Android after auto reload on gameover in some cases
 * Builtin browser on Android only plays audio background, not actions, and background will not play on reload
 * Chrome on Android 4G is choppy, but not sure this is new or not exactly

## Firefox Debug

Could reproduce the issue easily.
Do see some spikes when trying to execute Firefox with process monitor, after the launch screen.
Can't really see anything specifically related to why firefox is crashing.

## Reverting to first Howl version

Took out the modularity refactoring and point factor displays to retest.

* I was able to reproduce the firefox crash
* Builtin only plays the background audio
* Chrome appears choppy on 4G

So, refactoring stands. Either way, probably reload crash could be related to invalid state of variable disposal.

## IE9 does not launch

The audio callbacks never go through on IE9. I'm OK with that. Screw you, users of IE9. 

## All but the cookie

I worked in the concept of lives and levels a bit with a timer. Score reset if you hit the hater. Entire system resets after 3 levels. 

No high score at this point.

## Used jquery-cookie

[[jquery-cookie|https://github.com/carhartl/jquery-cookie]] now in use for high score.

## lost functional way..

Note: refactoring has led astray from functional/immutable values, mostly in the utils area and other multiplier factors. Not sure best way to handle this just yet.