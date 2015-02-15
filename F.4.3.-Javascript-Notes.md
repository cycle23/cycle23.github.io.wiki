h2. External Anonymous Wrapper and Self Execution

Wrapping external item in anonymous function allows internal hiding of definitions.

Not used in alphabet, but in the earlier canvas paint example, window and undefined were passed into the external anonymous function. This is explained here in [[Self Executing Anonymous Functions|http://markdalgleish.com/2011/03/self-executing-anonymous-functions/]].

'window' is exposed to allow input and output of the external variables we desire to use and 'undefined' is declared, although I'm still not 100% sure I follow the reasoning for that one, other than to make sure it is defined regardless of platform.

h2. Null Coalescing Operator Object Creation

http://stackoverflow.com/questions/476436/is-there-a-null-coalescing-operator-in-javascript/476445#476445

Simply explained:
```
object || (object = Object.create(...))

alert(Boolean(null)); // false
alert(Boolean(undefined)); // false
alert(Boolean(0)); // false
alert(Boolean("")); // false
alert(Boolean("false")); // true -- gotcha! :)
```

