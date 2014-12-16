First, trying to determine how jquery.mb.audio works.

Turns out mostly it swings on seekable, currentTime and timeout features of the "Player", which is basically the HTML5 HTMLMediaElement.

I've also found a blur muteAll event but no returning focus when testing in Chrome.

