My first experience with the [[Canvas Paint|https://github.com/Reactive-Extensions/RxJS/blob/master/examples/canvaspaint/canvaspaint.js]] example ran into issues due to an external distraction while I was reading and entering the code before debugging.

I had not entered closing lines:
```
    main();
}(window));
```
which led to nothing launching any activity. Took a while of first suspecting some browser specific or packaging issue before discovering this goofy omission.

After that I had fun tweaking the skip setting in the mouseDiffs function:
```
            var mouseDiffs = mouseMoves.zip(mouseMoves.skip(10), function(fst, snd) {
                return {first: getOffset(fst), second: getOffset(snd) };
            });
```
A skip of ten produced interesting effects as it would lead to the strokes skipping 10 coordinates each, creating a sort of [[Spirograph|http://en.wikipedia.org/wiki/Spirograph]] effect.
