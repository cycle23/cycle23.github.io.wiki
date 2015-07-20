
https://github.com/cycle23/cycle23.github.io/wiki/C.3.--Cities-Skylines-Object-not-Found-Asset-error

# Sims4 and Adobe Premiere Editing

A side project involves use of Sims4 and Adobe Premiere.

More info here if I want to then inject videos back into the game:
[[Replace TV Programs in Sims4|http://www.modthesims.info/showthread.php?t=533897]]

More [[info here for Sims 4 cheats|http://www.reddit.com/r/sims4Cheats/wiki/index]] that also help get desired effects.

Saving the videos Uncompressed seems to fail badly at high quality. The next level down is a good 30fps and 1024x576. However, trying to import that seems to fail during export to H.264 and also has artifacts seen during preview. The medium level outputs at 15fps. Doesn't help to change resolution.

# VLC

I installed the [[VLC codec extension package|http://www.vlccodec.com/]] as well as a [[VP6/VP62|http://en.wikipedia.org/wiki/VP6]] [[codec package|http://marc.simon999.free.fr/vp6_vfw_codec.exe]].

Didn't seem to help Premiere altogether as the feed there is glitchy. Maybe it uses some other decoder for VP6.

What did help was using VLC to re-encode as [[VP8|http://en.wikipedia.org/wiki/VP8]], which now allows clean video editing and previews. It was a costly jump at first, but worth it. 

From bat file:

    for %%a in (*.avi) do "C:\Program Files\VideoLAN\VLC\vlc" --encoder=VP80 \
        --extraintf=http:logger --verbose=2 --file-logging --logfile=convert.txt -I dummy "%%a" \
       --sout=#transcode{vcodec=VP80,acodec=mp3}:standard{access=file,mux=avi,dst="%%~na"_vp8.avi} \
       vlc://quit

Important to note you must specify the codec in uppercase, at least on Windows. I chased that one for a while before it finally clicked.

After a bit of editing I am trying to do further conversions with 4096 video bitrate and audio-sync options in transcode:

    #transcode{vcodec=VP80,acodec=mp3,vb=4096,ab=192,channels=2,audio-sync}

Tried 10Mbps and 350kbps for audio/video and had similar results.

The glitches in video seem to come from the original source in some instances. The audio sync issue is introduced during transcoding. Looking into constant bit rate vs. variable. May need to extract the audio separately and patch the wav back in after the fact.

Tried the vlc "threads=" option but I think that is probably requiring a special build. It seemed to divide the job, but only run one thread.

# HandBrake

[[HandBrake|https://handbrake.fr/]] is a nifty free tool that is allowing me to get more fine grained control on transcoding. I believe I can get to most of these options via vlc, but for now, the main thing is being able to set a constant framerate. Perhaps forcing "fps=30" is the way to go on VLC.  (note: that did not help)

I'm using H.264 at "Fast" level, constant 30fps, etc. 

Using "Very Fast" had no noticeable quality drop and was 3x faster during encoding. 

File sizes are 3x bigger than before, but that should not be an issue.

# Sims 4 Video Recording Options

It turns out I can change to 10000 bitrate on the initial dump, although I tried to just use "vp8", but it did not change the artifact issue in Premiere, so sticking to the vp6 and HandBrake conversion.

[[Sims 4 Tips|http://kotaku.com/small-ways-to-make-your-sims-4-experience-way-better-1630713426]]

And also saving at 1920x1080.

    [VideoRecording]
    LowQuality = video:vp6, audio:adpcm, fps:10.0, bitrate:1000
    MediumQuality = video:vp6, audio:adpcm, fps:30.0, bitrate:4000
    HighQuality = video:vp6, audio:adpcm, fps:30.0, bitrate:10000
    MaxQuality = video:rgb24, audio:adpcm, fps:30.0, bitrate:10000
    Small = 320, 0
    Medium = 640, 0
    Large = 1920, 1080

Using TAB camera mode and other settings allow even more fine grained camera control as well as field of view.

[[Video Hints for Sims4 Camera|https://www.youtube.com/watch?v=KNVB0_OWKCw]]

# Blu Ray

I also had a little fun today with blu ray. In the end, the way to get that solved was to install mkvtoolnix and UI to rip the content that I owned because there was otherwise no way to play it on the system direct from blu ray.