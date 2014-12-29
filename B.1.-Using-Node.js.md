I'm working on using node.js to help just get some basic examples of Rx usage in place.

With my windows install, I needed to navigate to c:\dev\nodejs from the "Node.js command prompt" as Administrator and just use "npm install" for modules, then run node there. I'm not sure why "npm install -g" is not working as expected, but not debugging for now.

ECMA6Script is used in some of the examples, and able to get that in Node using [[es6-module-loader|https://github.com/ModuleLoader/es6-module-loader]]

But that doesn't seem really what I need, instead, I think it is already built in with options at runtime:

[[DailyJS - Preparing for ES|http://dailyjs.com/2012/10/15/preparing-for-esnext/]]

ie: 

    node --harmony

However, that also does not work right, as Set there is not defining proper Array items such as .prototype.size.

Same with Map.

And probably no Generator, so not even trying.