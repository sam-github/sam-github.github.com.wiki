Build Tools
===========

I hate autoconf, and the little I've seen of cmake hasn't made me love it.

Need something better, something that does tiny lua projects, and bigger stuff.


## gnu make

- <http://evbergen.home.xs4all.nl/nonrecursive-make.html>
- <https://github.com/dmoulding/boilermake>


## gyp

Used by google chrome, and node.

- [tutorial and example](http://n8.io/converting-a-c-library-to-gyp/)

## autosetup

A TCL interpreter base thingy that does platform tests, and generates
a build file.  Build file could be in any language (such as gmake, or
perhaps ninja?).

Looks nice, but not enough specific support for Lua.

- Home: <http://msteveb.github.com/autosetup/>
- Example Lua Project: <git@github.com:sam-github/udns-lua.git>


## premake

- <http://industriousone.com/sample-script>


## ninja

Fast make replacement, perhaps use:

- <http://martine.github.com/ninja/>


## autotools/libabc

Maybe autotools aren't actually so bad?

I'm skeptical, but at least, that's what the libabc authors say, maybe give it a try.

- libabc: <https://git.kernel.org/?p=linux/kernel/git/kay/libabc.git>
- tutorial: <http://www.lugod.org/presentations/autotools/presentation/autotools.pdf>


## mk-configure

Consider using mk-configure as a replacement for autotools.

- <http://sourceforge.net/projects/mk-configure>
- <https://github.com/cheusov/mk-configure>

It is a portable general purpose build automation system that has
support for Lua.

You can find simple examples under

    examples/hello_lua{,2,3}

directories on github.

