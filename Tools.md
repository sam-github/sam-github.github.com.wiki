# Notes on Tools

## sent - text based presentation software

- https://tools.suckless.org/sent/

## Keymappings

- caps-lock:
  - `setxkbmap -option ctrl:nocaps` for
    [Lubuntu](/etc/xdg/lxsession/Lubuntu/autostart) or
    [Xubuntu](http://askubuntu.com/questions/149971/how-do-you-swap-or-remap-control-and-caps-lock-keys-in-xubuntu)

- Do a `man synaptics`, it seems many disagreeable mouse pad behaviours are configurable.

- See xubuntu [mouse docs](http://docs.xfce.org/xfce/xfce4-settings/mouse) for more on touch pad configuration.

- pavucontrol, a sound configuration utility for when control bar is broken


### kscreen

- kscreen-doctor
- kscreen-console config

### ctags

- ctags has new options, try them

	!/usr/bin/ctags --totals -R --fields=+iaS --lua-kinds=+f --extra=+fd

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

## console graphics...

https://twitter.com/thingskatedid/status/1316074032379248640

https://sw.kovidgoyal.net/kitty/

### Clojure

To try:

- <https://github.com/tpope/vim-fireplace>
- <https://github.com/guns/vim-clojure-static>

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

## HTTP clients

- https://httpie.org/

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

## Markup

- [github flavored](https://help.github.com/articles/github-flavored-markdown)
- [node.js](marked)
- [tools rundown](https://github.com/cko/markdown-node-guide)

## json

- "sed for json": http://stedolan.github.io/jq/
  - https://jqplay.org/

- gron: turn json into fully specified/greppable form:
  - https://github.com/tomnomnom/gron

## Linux

- htop
- systool/sar

Thinkpad and other battery monitoring:
- https://linrunner.de/tlp/faq/battery.html 

## OS X

- sudo dtruss -t write master/out/Release/node issue7155.js

## General

### recoll

- [home](http://www.lesbonscomptes.com/recoll/)

## Libraries

### Crypto

- axTLS <http://sourceforge.net/p/axtls/code/229/tree/>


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

### vim-based slideshow

- https://github.com/jclulow/vtmc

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

## feh

    feh -G -F -Z --draw-filename --edit --recursive --sort name --version-sort
