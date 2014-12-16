First, trying to determine how jquery.mb.audio works.

Turns out mostly it swings on seekable, currentTime and timeout features of the "Player", which is basically the HTML5 HTMLMediaElement.

I've also found a blur muteAll event but no returning focus when testing in Chrome.

This does not seem to be related so far to this issue. Everything seems to line up from perspective of alerts and such, but no sound.

Keep in mind this is also true for just trying to play direct audio. 

May try: http://jplayer.org/latest/developer-guide/

But assume same issues may crop up.

Useful info here for debugging:

http://stackoverflow.com/questions/25023211/html5-audio-why-not-working-on-ios-no-autoplay-involved

Using this I see "canplay" event only but no play event in iOS.

Biggest clue seems to be that you need synchronous event management to trigger audio in iOS, and with RxJS, I am definitely not synchronous.

Looks like it will be useful to use something like: http://www.sitepoint.com/debugging-mobile-with-jsconsole/

Using this shows the same results.. no play or error events, only registering the canplay event when running on iOS.

And found another site for more info:

https://remysharp.com/2010/12/23/audio-sprites

And:

http://stackoverflow.com/questions/25509632/audio-element-refuses-to-fire-play-event-on-android for more events

This URL is the one I've got for debug:
http://jsconsole.com/?%3Alisten%20F669B7E1-7ED2-4983-8E15-51D1C7A563C0

I'm seeing more events from the recent add, but no pause or play. Can now start to narrow down on the issue, but the most reasonable assumption is that somewhere the system now thinks I am violating the "synchronous" issue due to the callback soup here.