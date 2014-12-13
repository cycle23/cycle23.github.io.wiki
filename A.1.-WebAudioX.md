https://github.com/jeromeetienne/webaudiox

Using this library works well on Chrome on Android as well as other platforms and Firefox on both as well. It did not work on IE11 on Windows 8.1 or Safari on iOS.

I still have issues as well on iOS with timing of audio with the other lib.

The two together seem to almost get there, so combining them or learning more about webaudiox efforts/shim for these platforms may help.

It'd be nice to have this unified. The bit says it should work fine for iOS. Maybe I'm missing something for that.

Turns out I'm having trouble with Chrome and Safari on iOS. 

At this stage, I may first spend some time just playing around with audio options and maybe building my own idea of a reactive sound effects toolkit. 

And I've discovered as well that the reactive streams are tripled up in a bad way in regard to the pinkie stream.. so jump was being called 3 times with same event values, etc.

Simplifying does not improve the situation on iOS or Android. Still need wifi for Android unless using WebAudio and still have issues with iOS (need to validate again later with WebAudio).

Did validate things work fine on Mac as well, so now I really only have an issue with iOS and sound playing more or less randomly. This could be audio formatting issues with ogg. or mp3.. need to test that specifically.