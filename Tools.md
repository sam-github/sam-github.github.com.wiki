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

- <http://sparkleshare.org/>

## Todo and Project

- <http://taskjuggler.org/>

- make list of txttodo tools to evaluate

## Time Tracking

- gtimelog, looks like a good, simple tool
    - has an interface into tasks.txt, maybe I can change it so it use todo.txt
      formatted todo lists
    - Can append time entries using this script:

         echo "`date "+%F %R"`: $1" >> ~/.gtimelog/timelog.txt

## Libraries

### Crypto

- axTLS <http://sourceforge.net/p/axtls/code/229/tree/>


### Option Parsing

- [docopt](http://docopt.org)


## Virtualization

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

