Lua Documentation Tools
=======================

I use my own luadoc which has super simple markup, that
works with both lua, AND with C bindings.

I would like to find better:

- simple inline markup
- can generate nice home/doc pages for lua projects
- must support C as well as lua


- <http://davidhollander.github.com/ox/files/ox.core.html>


## My luadoc

- [my luadoc](https://gist.github.com/4348213)


## Docco

- [Home](https://github.com/jashkenas/docco)
- <http://jashkenas.github.com/docco/>

Interesting literate programming tool... seems to be implementations
in several languages, including [lua](http://rgieseke.github.com/locco/)


## ldoc

- <http://stevedonovan.github.com/ldoc/>
- <http://steved-imaginaryreal.blogspot.com/2011/12/documenting-lua.html>
- <http://stevedonovan.github.com/winapi/api.html>

- "first comment must be a doc comment" - this is silly, the first comment
  should be the standard copyright statement...
- <https://github.com/geoffleyland/LDoc>, removes above restriction, should
  us it instead
- has tons of issues reported... Steve isn't dealing well with the requests
- Kind of annoying to use, randomly ignores doc text, needs lots of
  trial and error.


## restructured text

http://docutils.sourceforge.net/docs/user/rst/quickstart.html

http://docutils.sourceforge.net/rst.html

## tomdoc

http://tomdoc.org/

https://gist.github.com/1613177

## anansi

?

## luadoc


FWIW: I've had good success with a slightly modified LuaDoc on our C
binding code that had LuaDoc-style comments wrapped in C comment
blocks.

This is (ab)using the fact that LuaDoc takes a naive approach at
extracting the documentation: it simply searches for the marker
indicating the start of documentation and ignores all the rest.

    /*
    ------------------
    -- This is my module doing ...
    ------------------
    module("mymodule")
    */

    /*
    ------------------
    -- My foo function.
    -- @name foo
    -- @type function
    -- @param bar Whether you want bar (boolean). Optional; default is false.
    ------------------
    function foo(bar)
    */
    static int mymodule_foo(lua_State *L)
    {
     ...
    }

