# Node and Javascript

## Code style

- [npm](https://npmjs.org/doc/coding-style.html)
- [google](http://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml)
- [node](http://nodeguide.com/style.html)
- advice on coding [patterns](http://caolanmcmahon.com/posts/nodejs_style_and_structure/)


## Docs

- [nodemanual](http://nodemanual.org/latest/)
- [example addon](https://github.com/rvagg/node-addon-examples)


## 0.12 roadmap

node:

- cluster round robin,
- http refactor,
- tls refactor

libuv:

- edge-triggered i/o
- async file i/o on linux
- threadpool rework


## Modules

- sinon
- async to step


## 0.12 roadmap

node:

- cluster round robin,
- http refactor,
- tls refactor

libuv:

- edge-triggered i/o
- async file i/o on linux
- threadpool rework


[2013-06-26 10:45:41 AM] Ben Noordhuis: process._getActiveHandles() and
process._getActiveRequests()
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


