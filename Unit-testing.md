Comments on lua and C unit test frameworks
==========================================

Found names of frameworks at <http://lua-users.org/wiki/UnitTesting>.

At first, I thought we should use lunit, with my
[patches](https://github.com/sam-github/lunit),
but after seeing the effort to port to lua5.2, I don't think
using the module command, and having it setup the modules
environment to support unit test functions is
a good approach anymore.

I think lua-TestMore looks promising.


Test Anything Protocol
----------------------

A way of any test framework reporting output, output format is
described [here](https://en.wikipedia.org/wiki/Test_Anything_Protocol)

lua-TestMore uses TAP, as does libtap (for C).

libtap
------

- Home: <http://jc.ngo.org.uk/trac-bin/trac.cgi/wiki/LibTap>
- Fork: <http://www.shlomifish.org/open-source/projects/libtap/>
- Article: <http://onlamp.com/onlamp/2006/01/19/libtap.html>


lua-TestMore
------------

- Home: <https://github.com/fperrad/lua-TestMore>
- Docs: <http://fperrad.github.com/lua-TestMore/testmore.html>


btest
-----

- Home: <http://www.bro-ids.org/development/README.btest.html>

Tool to run shell-based tests.


busted
------

- Home: <http://olivinelabs.com/busted/>

Telescope
---------

- Home: <https://github.com/norman/telescope>

Mongrel2's Tir is using it, give it another look?


lunit.lua
---------

- Source: <git://repo.or.cz/lunit.git>
- Fork: <https://github.com/sam-github/lunit>

- Has a weird shell-script wrapper, but not necessary to use, just call 
  lunit.main().

- The lunit script fails for me (down.lua) with bizarre error messages,
  not sure why, and its construction makes it hard to figure out!

- Distinguishes between error/assert and it's internal assertions.

- Doesn't accept a fmt string  + .. for the assert msg

- Should support a -t argument, but I'm having trouble using it from lunit. It 
  does work from lunit.main(), but irritatingly involves matching the entire
  test name, which I fixed.


lunity.lua
----------

- Source: <http://phrogz.net/lua/lunity.lua>

- Seems to be a not-well-justified clone of lunit, basically feature 
  compatible, with slightly different names, and two missing features.

- There isn't any way to report over tests from multiple modules, other than 
  just running them individually.

- Doesn't distinguish between errors (calling nil, bad calls, etc.) and unit
  test assertions.

moonunit
--------

- Source: <http://svn.apache.org/repos/asf/httpd/mod_wombat/trunk/test/moonunit.lua>

- Too simple to be considered.

luaunit
-------

- Too OO, its too pythonically heavyweight for lua


shake
-----

Too weird, and doesn't allow running single testcases.


...
---

All the behaviour and spec driven were way too heavy weight, and syntactically 
heavy.


