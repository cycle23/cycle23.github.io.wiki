My initial inspiration for getting my github going was viewing Bodil Stokke's jQuery RxJS presentation: 

https://www.youtube.com/watch?v=FLSNm7AIBoM

That led me to her Purescript implementation: https://github.com/bodil/purescript-is-magic

My first attempt required a bit of footwork.

First, installing Haskell for the "cabal" command line, as well as npm and bower.

Possibly, but not sure, need to run Windows command prompt, or just needed to be sure other steps were taken, as there was an issue with purescript dependency:

```diff
--- a/bower.json
+++ b/bower.json
@@ -11,6 +11,13 @@
     "output"
   ],
   "dependencies": {
-    "purescript-signal": "~1.2.0"
+    "purescript-signal": "1.2.0",
+    "purescript-timers": "0.0.5",
+    "purescript-dom": "0.1.0"
+  }
```

And then first running:

```sh
> bower install purescript-timers#0.0.5 
```

Without this before running the instructed steps, I'd end up with purescript-signal#2.0.2, *-timers#0.0.7, etc., and then an error and no progress was made. 