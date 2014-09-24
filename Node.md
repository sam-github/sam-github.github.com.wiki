# Node and Javascript

## Code style

- [npm](https://npmjs.org/doc/coding-style.html)
- [google](http://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml)
- [node](http://nodeguide.com/style.html)
- advice on coding [patterns](http://caolanmcmahon.com/posts/nodejs_style_and_structure/)

## Multi-threading helpers

- backgrounder.js
- `threads_a_go_go`
- web worker
- hood.ie
- superflous.io?

## Doc tools

- http://daux.io/
- sl jekyll...
- docco
- jsdoc, w/extras

- json from jsdoc: https://github.com/visionmedia/dox
- markdown from dox: https://github.com/codeactual/apidox
- html from dox: https://github.com/punkave/dox-foundation
- review of a alternatives to dox:
  - http://dailyjs.com/2011/01/13/framework-part-46/
  - http://dailyjs.com/2011/01/20/framework-part-47/

## Docs

- [nodemanual](http://nodemanual.org/latest/)
- [example addon](https://github.com/rvagg/node-addon-examples)
- JS:
    - <http://tech.pro/tutorial/1669/21-javascript-parts-i-struggle-to-remember->
- http://www.slideshare.net/MattSergeant/rails2-node

## Modules

- sinon
- async to step

## Release Engineering

Dav Glass (@davglass) has a talk at NodeConf.EU about the build & CI & deployment process they have at Yahoo:

  http://www.slideshare.net/davglass/node-confeu

common deploy strategy is node behind nginx... does this help?  https://github.com/phusion/passenger/wiki/Node.js

## 0.12 roadmap

- joyent/node/#6252, Trev's list of things he'd like to do

node:

- cluster round robin,
- http refactor,
- tls refactor

libuv:

- edge-triggered i/o
- async file i/o on linux
- threadpool rework

## App servers

Kraken-js
The framework that started it all. This is the glue that holds everything
together. Kraken-js is built on top of the tried and true Express webapp
framework, and further streamlines it. It gives you a clean webapp structure
that will induce developers to write neat, well organized code. When used in
combination with the other modules, it makes it easy to set up robust
applications.
To make things even easier for adopters, we are also providing a Yeoman
generator for Kraken apps. By simply typing `yo kraken` you will have a
ready-to-run basic application.
- http://www.nearform.com/nodecrunch/?p=109#.Un0VSReJB-M

Yeoman, Bower, Grunt

Kappa

One of the main challenges faced by the enterprise, is the need to deploy
private modules in an efficient manner. Existing solutions often entail
replicating the public npm registry in its entirety, in order to deploy a few
packages privately. Kappa is a smart npm proxy that allows public and private
npm packages to be fetched from the right place. This means that companies can
have a private npm server that only holds their modules. When a project
requires either private or public modules, Kappa will transparently deliver
them. In addition it will soon support licensing checks, blacklisting,
statistics, and more!



## Tips and Tricks

abort on uncaught exception, a flag to do that exists

core files... gdb macros to dump js stack frames and objects?

https://github.com/trevnorris/tracemeur

http://www.joyent.com/blog/walmart-node-js-memory-leak

    [2013-06-26 10:45:41 AM] Ben Noordhuis: process._getActiveHandles() and
    process._getActiveRequests()

    process._getActiveHandles().forEach(function(handle) {
        if (handle.unref) handle.unref()
    })


    [2013-06-26 10:45:56 AM] Ben Noordhuis: that's for node handle/req wrap objects
    [2013-06-26 10:46:32 AM] Ben Noordhuis: in gdb, you can `call
    uv_print_all_handles(0)` and `call uv_print_active_handles(0)`
    [2013-06-26 10:47:36 AM] Ben Noordhuis: listing handles that 'become ready' is
    not really possible right now, there's not a single list of handles that are
    somehow primed
    [2013-06-26 10:48:02 AM] Ben Noordhuis: i've considered adding that but the
    current approach gives better performance because you can dispatch earlier
    [2013-06-26 10:49:20 AM] Ben Noordhuis: btw, the legenda for
    uv_print_{all,active}_handles is A=active, R=ref'd, I=internal


>> (node) warning: Recursive process.nextTick detected. This will break in
>> the next version of node. Please use setImmediate for recursive deferral.
>> RangeError: Maximum call stack size exceeded
>
> The weird thing is, courtesy of grep I'm confident that we do not utilize
> process.nextTick anywhere; neither in our code nor in any modules we use.
>
> Any advice on figuring this one out?

`--trace-gc`: https://github.com/joyent/node/issues/6258

You can start node with --trace-deprecation or --throw-deprecation to
see where the warnings come from.

- How to do above from inside mocha? Can be set in env?

Forgot to mention, you can get a reasonable approximation of non-idle
time by passing -j or --js to the tick processor.  That filters out
samples that aren't accountable to JS land.

https://gist.github.com/trevnorris/7712539

```
If you've installed node from nodejs.org installer, how do you get the d8 tick processor? do you have to download src, and build? if you build, won't the
addresses be different, so an existing v8.log won't be processable?
indeed, I'm not seeing it failing now too
octetcloud: npm install -g tick-processor
octetcloud: what indutny said
octetcloud: btw, try #nodejs channel for this ;)
octetcloud: you can build from deps/v8
tick-processor module will fail if running stuff on master
tjfontaine: master is not on nodejs.org
octetcloud: here are some steps: https://gist.github.com/trevnorris/7712539
octetcloud: alternatively you could use dtrace ;)
indutny: thanks, I'll try the npm install, just to see what it looks like for people who don't run from src
octetcloud: once spawnSync makes it into node we can easily shim the environment and make the tick processor run in node with proper symbol resolution, hmm?
what does spawnSync have to do with that?
tjfontaine: the tick processor script calls some d8-specific functions to spawn nm
oh that sort of stuff
```


## C++ API

- <http://izs.me/v8-docs/classv8_1_1Object.html>
- https://code.google.com/p/v8/
- v0.11 has v8: '3.25.30', v8/v8.git is at: ?
- Building: <https://code.google.com/p/v8/wiki/BuildingWithGYP>
- how to compile js to see what it looks like?
- [Breaking V8 Changes](https://docs.google.com/a/strongloop.com/document/d/1g8JFi8T_oAE_7uAri7Njtig7fKaPDfotU6huOa1alds/edit)


- <https://developers.google.com/v8/get_started>

- An isolate is a VM instance with its own heap.
- A local handle is a pointer to an object. All V8 objects are accessed using
handles, they are necessary because of the way the V8 garbage collector works.
- A handle scope can be thought of as a container for any number of handles. When
youve finished with your handles, instead of deleting each one individually you
can simply delete their scope.
- `Local<...>`, ... go into a HandleScope, for auto-dispose?
- A context is an execution environment that allows separate, unrelated,
JavaScript code to run in a single instance of V8. You must explicitly specify
the context in which you want any JavaScript code to be run.

- <https://developers.google.com/v8/embed>

Handle is base, from that are Local (go in HandleScope), and Persistent
(manually managed scope). Constructors (String::New) seem to return Locals.

`return Local<Array>();` ... seems to do exactly what you are not supposed
to do... whats up?


