# Reading, one day, when I have time...


## Character encoding

- <http://nuclearsquid.com/writings/ruby-1-9-encodings/>
- <http://yehudakatz.com/2010/05/05/ruby-1-9-encodings-a-primer-and-the-solution-for-rails/>
- <http://blog.grayproductions.net/articles/ruby_19s_three_default_encodings>
- <http://blog.grayproductions.net/articles/ruby_19s_string>


## Watch queue

- 45min, http://www.youtube.com/watch?v=73XNtI0w7jA&feature=player_embedded
- 30min, http://www.youtube.com/watch?v=2RXprpqRsfc

## Read queue

## Node

- http://www.futurealoof.com/posts/broken-promises.html
- interesting reading: <http://www.futurealoof.com/posts/the-tolerance-of-maturity.html>
- <http://inimino.org/~inimino/blog/javascript_semicolons>
- <http://blog.izs.me/post/2353458699/an-open-letter-to-javascript-leaders-regarding>
- <http://javascriptweblog.wordpress.com/2011/02/07/truth-equality-and-javascript/>
- <https://github.com/isaacs/slide-flow-control>
- js exec model details: <http://dmitrysoshnikov.com/ecmascript/javascript-the-core/>
- <http://www.eriwen.com/javascript/cps-tail-call-elimination/>
- <http://howtonode.org/>
- <http://nikhilm.github.io/uvbook/>
- http://www.rabbitmq.com/blog/2011/07/08/puka-rethinking-amqp-clients/


## Incoming

- <http://vimdoc.sourceforge.net/cgi-bin/vimfaq2html3.pl>
- https://github.com/blog/967-github-secrets
- https://code.google.com/p/kernel/wiki/AIOUserGuide
- http://www.fsl.cs.sunysb.edu/~vass/linux-aio.txt
- [fluent interfaces](https://github.com/postwait/node-amqp)
- <http://vimeo.com/groups/waza2012/videos/49718712>
- <http://nick-black.com/dankwiki/index.php/Libtorque>

- <http://gcc.gnu.org/codingconventions.html>

- [low latency 
sockets](http://www.linuxplumbersconf.org/2012/wp-content/uploads/2012/09/2012-lpc-Low-Latency-Sockets-slides-brandeburg.pdf)


The race to the lowest latency has sparked user space stacks. Most bypass the
kernel stack:

Examples include OpenOnload® application acceleration,
Mellanox Messaging Accelerator (VMA), RoCEE/IBoE,
RDMA/iWarp, and others [1]
[1] see notes for links to above products

http://queue.acm.org/detail.cfm?id=1814327


Rewrite pack patches for overflow like below:

- <http://www.pixelbeat.org/programming/gcc/integer_overflow.html>
- <https://lwn.net/Articles/510443/>


- [new user-space connection tracking helper infrastructure ](https://lwn.net/Articles/500196/)


- can vmslice(2) be used to move from PF PACKET ring buffer, to packet socket?


- <http://www.aosabook.org/en/nginx.html>

- netperf

- [Recently-revised IETF I-Ds about IPv6 security](http://seclists.org/fulldisclosure/2013/Jan/135)

 ntar binding, new version of pcap format

 http://www.winpcap.org/ntar/

  Security Assessment of the Internet Protocol version 4

  http://tools.ietf.org/html/draft-ietf-opsec-ip-security-02


read - Ensuring data reaches disk

https://lwn.net/Articles/457667/

eventfd/signalfd

epoll, time to learn the linux stuff.

websockets...

http://tools.ietf.org/html/draft-ietf-hybi-thewebsocketprotocol-17

packet generators

ostinato: http://code.google.com/p/ostinato/

mausezahn: https://github.com/uweber/mausezahn

 tcptrace a vortex/swirl connection


and ask vortex about my vortex benchmark, also write the benchmarks against zmq.

tcpflow, check against this:

http://queue.acm.org/detail.cfm?id"09336

mine http-parser for swirl api ideas

https://github.com/ry/http-parser

mapreduce

http://labs.google.com/papers/mapreduce.html


 read: meet the lockers

http://lwn.net/Articles/453685/#Comments

## rest

http://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm

http://readthedocs.org/docs/restful-api-design/en/latest/intro.html
http://readthedocs.org/docs/restful-api-design/en/latest/scope.html

http://kinderman.net/2010/06/23/approaching-pure-rest-learning-to-love-hateoas


linux socket options to access TCP stats, and amount of  buffered data

http://linuxgazette.net/136/pfeiffer.html

man 7 tcp, TCP_INFO and SIOCOUTQ



Github todo:

- Get luasocket API docs showing up
- Use github links for libnet versions
- Change name to octet?
- Start using my sam@octetcloud.com email address?
- http://help.github.com/set-your-user-name-email-and-github-token/


http://pragprog.com/book/bhtmux/tmux

libnet packages on github:

https://github.com/downloads/rrthomas/luaposix/luaposix-5.1.15.tar.gz

For anyone else trying to release nicely via github (i.e. with
source/binary distributions, not just git tags), there's a handy
script to upload releases, but you have to find the recent fork which
updates it to use the JSON interface, as the official XML-based
version doesn't work any more:

https://github.com/nmathewson/upload/tree/switch_to_json

Once you've actually got used to all this stuff it's much easier to
use than LuaForge, which I wish well in its new catalogue-only format.



# Network related reading

- [Recently-revised IETF I-Ds about IPv6 security](http://seclists.org/fulldisclosure/2013/Jan/135)

Projects:

# Read

- container_of() macro
- sphinx doc tool
- Terminator window manager
- fsnotify
- fadvise
- kvm/lxc/openvz - for work?
- LTTng, v2 + libust (user space tracing)
- ilog()
- awesome
- terminator

# Db

- sql2dot
- sqlite3: text search
- tree structure,
http://dev.mysql.com/tech-resources/articles/hierarchical-data.html
- map/reduce
- sqlite3: finish the book

# linux ipc -> in luasocket
- rs232
- netlink
- dbus
- ipv6+getaddrinfo
- unix domain (docs)

# web

- django
- rails
- sinatra
- mongrel2/tir

# protocols
- ipv6/na
- dhcp and dhcpv6 (trace and read)
- upnp (libupnp) (in ruby?)


# mq
- beep:
  - swirl->python/twisted?
  - benchmark+tcptrace+github
- zmq
- amq
- d-bus -> lua


Todo:

- split libnet-lua from libnet, and split others in thirdparty

Kernel tools:

- crash
- cramfs, best fs source
- lxr
- kernel makefiles support cscope/cbrowser: make cscope
- ketchup
- git quiltimport


Sat2:

- GPIO pins?
- use mdev
- module-less?
- use perf tools (perf/ftrace/lttng) to look at storms


Openembedded:

- bitbake adt-installer
- AUTOREV
- HOB
- buildbot: yoto-autobuilder


Download LFS material:

LF320
LF331

Links:

- elinux.org

- C http servers:
  - libsoup

# ipv6:

- need dns (use ipv4 with AAAA records, use dhcpv6, statically configure)
- deepspace6.net/docs/ipv6-satatus_page_apps.html

- ipv6 tunneling: 6to4 (can't work behind ipv4 nat), 6in4, teredo (can
work behind ipv4 nat)
- ipv6 tunnel providers: tunnelbroker.net, sixxs.net, gogonet.gogo6.com
- radvd
- <http://www.linux.com/learn/tutorials/428331-ipv6-crash-course-for-linux>
- <http://www.linux.com/learn/tutorials/308738-weekend-project-transition-to-ipv6>
