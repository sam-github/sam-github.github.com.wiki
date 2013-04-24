# Notes on Tools


## Vim

- <http://henry.precheur.org/2008/4/18/Indenting Python with VIM.html>

- x [pathogen](https://github.com/tpope/vim-pathogen)
- x [vim-git](https://github.com/tpope/vim-git.git)
- x [git gutter](https://github.com/airblade/vim-gitgutter)

- [sensible](https://github.com/tpope/vim-sensible)
- [markdown](https://github.com/tpope/vim-markdown)
- [commentary](https://github.com/tpope/vim-commentary)
- [speeddating](https://github.com/tpope/vim-speeddating)
- [surround](https://github.com/tpope/vim-surround)
- [syntastic](https://github.com/scrooloose/syntastic)
- [jshint](https://github.com/walm/jshint.vim)

### ctags

- ctags has new options, try them

	!/usr/bin/ctags --totals -R --fields=+iaS --lua-kinds=+f --extra=+fd

### Clojure

- <https://github.com/tpope/vim-fireplace>
- <https://github.com/guns/vim-clojure-static>

### Lua

- [lua-inspect](http://peterodding.com/code/vim/lua-inspect/)

## Window Managers

### Awesome

Try it out, it looks awesome.

- <https://lwn.net/Articles/467559/>

### i3wm

Maybe good, too.

### tmux & screen

Alternative approach to tiling.


## Synchronization

- eval google drive +tools/sync
- eval drobbox +tools/sync
- eval sparkleshare +tools/sync
- eval skydrive +tools/sync
- eval aerofs.com +ools/sync
- eval crashplan +tools/sync
- eval pogoplug +tools/sync
- eval unison +tools/sync
- eval oxygencloud +tools/sync
- eval spideroak +tools/sync
- eval owncloud +tools/sync

## Todo and Project

- <http://taskjuggler.org/>

- make list of txttodo tools to evaluate

## Time Tracking

- gtimelog, looks like a good, simple tool
    - has an interface into tasks.txt, maybe I can change it so it use todo.txt
      formatted todo lists
    - http://reinout.vanrees.org/weblog/2013/04/17/gtimelog-for-timelogging.html

## Libraries

### Crypto

- axTLS <http://sourceforge.net/p/axtls/code/229/tree/>


### Option Parsing

- [docopt](http://docopt.org)


## Virtualization

- [witbits](http://witsbits.com/)
- Vagrant
- Qemu: Light weight replacement for vmware? See qemu-kvm example
  [here](http://en.opensuse.org/SDB:KIWI_Cookbook_Own_Cloud)


## Databases

## Protocols

- Parsing using [ragel](http://www.complang.org/ragel/):
    - mongrel http parser: <https://github.com/zedshaw/mongrel2/blob/master/src/http11/http11_parser.rl>
    - generate .rl from abnf: <http://www.2p.cz/en/abnf_gen/>

## C Data Structures

- sglib: <http://www.xref-tech.com/sglib>

## Documentation

### showoff, markdown based slide show

- Example: <https://github.com/kalv/vancouver-ruby-async>

## xmind, mind mapping

## irc

- irssi: text irc client
- auto add channel:
    /channel add -auto #crunchbang Freenode
    /save
    /reload
- only last channel add seems to get saved, weird
- join: /join #libuv
- [some info on logging](http://jorge.fbarr.net/2010/08/10/introduction-to-irssi/)

