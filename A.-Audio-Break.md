Wanted to look into why the audio was not working properly on Android and iPad.

## JQuery.mb.audio

Found this cool stuff:
http://pupunzi.open-lab.com/2013/03/13/making-html5-audio-actually-work-on-mobile/

This project on GitHub:
https://github.com/pupunzi/jquery.mb.audio

Demos:
http://pupunzi.github.com/jquery.mb.audio/demo.html
http://pupunzi.github.com/jquery.mb.audio/demo_queue.html


May also look at:
http://jplayer.org/latest/developer-guide/

And:
http://www.schillmania.com/projects/soundmanager2

But the first one seems most applicable to what I'm wanting to do.. 

## Partial success

I was able to integrate the library in. 

I also added some gameOver reset logic as the audio required a start portion, so it made sense to reload.

Having issue now with Chrome on Android. One thing I did was use the latest jquery instead of, say, 1.9 as the original demo showed. However, as original demo has issues, probably not my problem.

Put comment there on the page, maybe will get a response. 

May be similar to: https://github.com/pupunzi/jquery.mb.audio/issues/11

I'd like to try to find out how to debug Javascript on Chrome on Android.

Also noticed that gameover would trigger three times on Chrome on my Windows box. For now this won't be an issue as I just trigger a page reload, but if I wanted other actions, it could be a problem. Probably due to the 3 items merged for the buffered input ticks? I may want to look instead at something that would only give me any of these values, not all 3.

## Android Update
4.1.1 seems to now allow audio, at least on the demo site. Reverting code I added to switch audio off for Android to test out the page.

It appears to work now on Chrome as well on my phone, but is a bit choppy in some regards. Surely this could be tuned a bit, and it is a good start.

## Wifi Update
It turns out that this is NOT the thing that fixed Chrome on Android. In fact, it is just enabling wifi. I validated this on a second device. No wifi, no audio, in fact freeze if I try in my app.. With wifi? Audio is fine.. app is fine.. 

## WebAudio API
Last note is that this may be the next thing to look at, WebAudio API. 


* https://github.com/jeromeetienne/webaudiox

Related:
* http://airtightinteractive.com/demos/js/reactive/
* https://chromium.googlecode.com/svn/trunk/samples/audio/samples.html
* http://jeromeetienne.github.io
* http://jeromeetienne.github.io/slides/webaudioapi/#1
* http://webaudio.github.io/web-audio-api/
* http://www.html5rocks.com/en/tutorials/audio/scheduling/
