My initial inspiration for getting my github going was viewing Bodil Stokke's jQuery RxJS presentation: 

https://www.youtube.com/watch?v=FLSNm7AIBoM

That led me to her Purescript implementation: 

My first attempt required a bit of footwork:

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
