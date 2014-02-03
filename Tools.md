# Notes on Tools

## Basic Setup

Private repos are at: <octet@octet.webfactional.com:/home/octet/webapps/git/repos/REPO.git>

- Chrome:
  - connect to work
  - mail extension
  - hangout extension
- mkdir ~/.etc, clone my config into it, symlink into it
- git clone subhelp
  - link zsh dotfile
  - link tmux dotfile
  - link git dotfile
  - install git-extras
- change shell to zsh
- mkdir {w,p,s}
- install vim-gtk
  - git clone .vim from dot-vim.git, link .vimrc
    - remember git submodule init/update!
- install gtimelog
  - git clone .gtimelog from dot-gtimelog.git
- install txttodo.sh
  - git clone .todo from dot-todo.git
- install tmux from ppa or src (no zoom on ubuntu)
- ssh
  - keygen
  - install keys on github and webfaction

- XXX get a shared drive setup:
  - google drive not supported on Linux :-(
  - sparkleshare is probably what I should use
  - dropbox is easy
  - btsync is possible

## Keymappings

- caps-lock:
  - `setxkbmap -option ctrl:nocaps` for
    [Lubuntu](/etc/xdg/lxsession/Lubuntu/autostart) or
    [Xubuntu](http://askubuntu.com/questions/149971/how-do-you-swap-or-remap-control-and-caps-lock-keys-in-xubuntu)

- Do a `man synaptics`, it seems many disagreeable mouse pad behaviours are confirurable.

- See xubuntu [mouse docs](http://docs.xfce.org/xfce/xfce4-settings/mouse) for more on touch pad configuration.

- pavucontrol, a sound configuration utility for when control bar is broken


## Vim

- <http://henry.precheur.org/2008/4/18/Indenting Python with VIM.html>

I use:

- [pathogen](https://github.com/tpope/vim-pathogen)
- [vim-git](https://github.com/tpope/vim-git.git)
- [git gutter](https://github.com/airblade/vim-gitgutter)

Todo:

- [sensible](https://github.com/tpope/vim-sensible)
- [markdown](https://github.com/tpope/vim-markdown)
- [commentary](https://github.com/tpope/vim-commentary)
- [speeddating](https://github.com/tpope/vim-speeddating)
- [surround](https://github.com/tpope/vim-surround)
- [syntastic](https://github.com/scrooloose/syntastic)
- [jshint](https://github.com/walm/jshint.vim)

- jshint integration
  - probably syntastic is the way to go:
    http://www.vim.org/scripts/script.php?script_id=2736
  - http://stackoverflow.com/questions/473478/vim-jslint
  - http://vim.wikia.com/wiki/VimTip476
  - http://jonathan.jsphere.com/post/9163688573/jshint-errors-in-your-vim-quickfix-window
  - https://gist.github.com/acdha/2855465
  - https://github.com/sleistner/vim-jshint

- http://learnvimscriptthehardway.stevelosh.com/chapters/42.html

### ctags

- ctags has new options, try them

	!/usr/bin/ctags --totals -R --fields=+iaS --lua-kinds=+f --extra=+fd

### Password Vaults

- http://sourceforge.net/projects/passwordsafe/

### Crypto

- https://www.howsmyssl.com/

### Jira/Atlassian/Confluence

- https://github.com/jedi4ever/markdown2confluence, or:

        %s/^#/h1/
        %s/^# /h1 /
        %s/^## /h2 /
        %s/^### /h3 /
        %s/^#### /h4 /
        %s/^- /* /
        %s/^  - /** /
        %s/\v\[(.*)\]\((.*)\)/[\1|\2]/c

### git

See [[Git]] for usage notes.

- [git-extras](github.com/sam-github/git-extras)
- [gist tool](http://defunkt.io/gist/)

On trial:

- [multi-repo git](https://github.com/joeyh/mr.git)

### Clojure

To try:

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

### tmux

- allowing C-TAB, etc, from xterm...
  http://stackoverflow.com/questions/15470001/bind-ctrltab-and-ctrlshifttab-in-tmux
  http://blog.hawkhost.com/2010/06/28/tmux-the-terminal-multiplexer/

- http://robots.thoughtbot.com/post/2641409235/a-tmux-crash-course
- http://robots.thoughtbot.com/post/1479709356/set-your-mouse-free
- session save, http://superuser.com/questions/440015/restore-tmux-session-after-reboot

## Synchronization

- eval google drive +tools/sync
  - slow to sync
  - only google docs
  - can't have multiple accounts (use with work, use for home, use with friend)
  - no linux support

- eval dropbox +tools/sync
  - fast syncing
  - can sync with multiple sources
  - one auth token... once you are logged in, you see all your dropboxes, so
    no priv seperation by computer

- eval bittorrent sync
  - good for very large data, because p2p
  - good security
  - good priv seperation
  - no storage in cloud... so only backup if you sync to some other location
  - can be slow

- eval https://spideroak.com/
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

## Markup

- [github flavored](https://help.github.com/articles/github-flavored-markdown)
- [node.js](marked)
- [tools rundown](https://github.com/cko/markdown-node-guide)

## json

- "sed for json": http://stedolan.github.io/jq/

## Linux

- htop
- systool/sar

## OS X

- sudo dtruss -t write master/out/Release/node issue7155.js

## General

### recoll

- [home](http://www.lesbonscomptes.com/recoll/)

## Libraries

### Node

- [extended asserts](http://chaijs.com/api/assert/)
- [tap](https://github.com/isaacs/node-tap)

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
- libnih

## Networking

- http://libtins.github.io/

## Documentation

### showoff, markdown based slide show

- Example: <https://github.com/kalv/vancouver-ruby-async>

## xmind, mind mapping

## irc

- weechat, text irc client merely bad, not horrible
  - to join, use "/join CHANNEL", to auto-rejoin, modify `irc.conf: freenode.autojoin = "..."`, and call /sfilter
    - XXX no way to make the above better?
  - stop join/quit:
    - <http://www.weechat.org/files/doc/stable/weechat_user.en.html#irc_smart_filter_join_part_quit>
    - <http://www.weechat.org/files/doc/stable/weechat_user.en.html#notify_levels>
    - alias.conf: sfilter, my alias for above
  - `/window splitv`: horizontal split
  - `/window b3`: go to window with buffer 3

- irssi: text irc client, horrible ancient thing, avoid
  - auto add channel: (only does last, edit config to do this)
    /channel add -auto #crunchbang Freenode
    /save
    /reload
  - join: /join #irssi, /part or /wc
  - meta-p, -n to go up down in history, but need to use screen on wf to scroll
  - [some info on logging](http://jorge.fbarr.net/2010/08/10/introduction-to-irssi/)
  - <http://blog.garion.org/2011/12/02/irssi-tricks-navigating-around/>
  - <http://quadpoint.org/articles/irssi/>


## CI Tools

- http://codebetter.com/codebetter-ci/
- <http://about.travis-ci.org/docs/user/getting-started/>

# Experience binding C into lua

Suggested dub: <http://realmensch.org/story/2012jan24/new-and-improved-lua-bindings>

Looks like its c++ only.
