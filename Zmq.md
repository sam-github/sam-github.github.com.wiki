# reliability

- Designing reliability <http://zguide.zeromq.org/page:all#toc89>
    - Discussion of what "reliability" means

## request-reply reliability

- Basic Request Reliability, aka "Lazy Pirate": [lpclient.c](http://zguide.zeromq.org/page:all#toc90)
    - Timeout and close, reconnect, and retry.
    - MW should do this on all REQ?
    - DM wouldn't need to do it if it was a 1-to-1 broker, but it is taking subscribe, and
      sending it to every Agent, so that means it does need robustness. And to decide what
      to do when some agents get subscribed, and others don't. I suspect that it should
      just RPY success to MW, and do the subscriptions in the background, and redo for
      every new connection, and for every agent that dies.

- Basic Reliable Queuing, aka "Simple Pirate",
    - "queue" is a ROUTER/ROUTER proxy, it discards on failure, and Basic Request
      Reliability already takes care of everything else.

- Robust Reliable Queueing, aka "Paranoid Pirate Pattern"
    - Combines previous two, but allows workers to recover, and detects if worker dies. We
      don't have workers, but this is the pattern that introduces heartbeats.
    - note on heartbeats: <http://zguide.zeromq.org/page:all#toc97>

- Heartbeating, <http://zguide.zeromq.org/page:all#toc93>
    - could heartbeat the data flow, so we know flow is alive
    - if flow restarts, and its port is ephemeral, DM needs to know and resubscribe

- Majordomo, a service oriented architecture <http://zguide.zeromq.org/page:all#toc99>
    - Seems to be combination of all of above.

- Titanic, stored request, stored response

- Binary Star, failover from primary to secondary

- Freelance pattern, a way to request the same thing of many servers
    - like DNS, you just want one response

## publish-subscribe reliability

- Last Value Cacheing, a PUB/SUB proxy
  - it uses XPUB to detect a new subscription, and republishes the last value for
    that subscribed pattern
  - XPUB doesn't report duplicate subscriptions, you need to set ZMQ-XPUB-VERBOSE
    for this technique to work

- Subscriber detecting it's too slow, aka "the suicidal snail"
    - sequence number method:
        - publish stamps seqno
        - subscriber detects seqno gaps
    - timestamp method:
        - timestamp when published
        - subscriber detects that gap between publish time and when it gets it is over
          threshold
        - this can be used to tune publish rate for PUSH: subscriber reports average
          latency to publisher, when latency grows too high, XXX SSSSSSS SSSSSS SSS
          publisher slows down


- High Speed Subscribers, aka "Black Box Pattern"
    - Uses "sharding" to get subscribed msgs from SUB, and push to workers
      using PUSH, allowing multiple workers to utilize multiple cores
    - device manager should perhaps PUSH, allowing multiple middleware workers

TODO PUB HWM, is there a queue per subscriber? one queue, with one HWM, and each
  subscriber is fed as fast as possible? I.e., in suicidal snail, will a slow
  subscriber cause everybody to suicide, or just itself?

- High Speed Subscribers, aka "Mad Black Box"
    - Like black box, but partition subscriptions (using sub pattern) across
      multiple processes, which pull from SUB and push into a PUSH. 

- ... there are a few more, not time to look further.

TODO look at ftserver2, czmq.h might have a nice API

TODO can a socket be "disconnected" from only one connection?

- RFCs for protocols, review for useful: <http://rfc.zeromq.org/>

TODO multicast group for agents to multicast their existence on?


Notes:
- Some comments from zmq author on [HWMs and relationship to buffer sizes](http://stackoverflow.com/questions/13867942/what-are-appropriate-settings-for-zmq-when-sending-500k-64-byte-messages)
- This toolkit might have solved lots of the problems we have:
  <http://zerorpc.dotcloud.com/>
- <https://gist.github.com/boothead/2994781>
- <http://www.aosabook.org/en/zeromq.html>
- Commens on explicity identities: <http://news.ycombinator.com/item?id=2671372>, and
  recommendation to use Clone pattern instead
  <http://zguide.zeromq.org/page:all#A-Shared-Key-Value-Cache-Clone-Pattern>

- Is middleware using redis? It has PUB/SUB:
  <http://robots.thoughtbot.com/post/6325247416/redis-pub-sub-how-does-it-work>

- Use Tornado event loop, not poller?
  <http://stackoverflow.com/questions/11192489/zeromq-poller-vs-tornados-eventloop>

- <gevent.org>, <https://github.com/traviscline/gevent-zeromq>

- <http://www.zeromq.org/docs:labs>

- <http://cloudless.io/>: 


TODO libavl, and others, http://adtinfo.org/

TODO 



# flow control

HWM = high water mark

PUB/ROUTER drop on HWM, others block.

TODO demonstrate blocking, and set explicit HWM

TODO use explicit broker, -B, option to all nodes

TODO zero-copy, zmq-msg-init-data?

# discovery problem

basic soln is fan in/out through proxy

# Shutdown

zmq-ctx-destroy, causing ETERM

shutdown message propogation

signal catching: put in common lib, see <http://zguide.zeromq.org/page:all#toc42>

TODO use node instead of daemon, and "n" suffix?


# Random notes

Also, AMQP and its alternatives:

http://en.wikipedia.org/wiki/AMQP

http://java.dzone.com/articles/concise-comparison-rabbitmq

JeroMQ, a full Java translation of the library.

http://bsonspec.org/


zhelpers.h, also CZMQ, which might be better for us to use in the long run. Also, maybe good
src of example code.

mspoller.c, basic example of a zmq poll-based server, but enhance with interrupt.c, so it
can be stopped.

Use valgrind in our QA, guide has a tutorial.

## PUB/SUB

This is meant for multicast group messaging. We shouldn't be using it....

    First, PUB sends each message to "all of many", whereas PUSH and DEALER rotate 
    messages to "one of many". You cannot simply replace PUSH with PUB or vice-versa and 
    hope that things will work. This bears repeating because people seem to quite often 
    suggest doing this.

    More profoundly, pub-sub is aimed at scalability. This means large volumes of data, 
    sent rapidly to many recipients. If you need millions of messages per second sent to 
    thousands of points, you'll appreciate pub-sub a lot more than if you need a few 
    messages a second sent to a handful of recipients.

- <http://zguide.zeromq.org/page:all#toc115>

Paper on it <http://www.250bpm.com/pubsub>

TODO zero-copy, zmq-msg-init-data?

Chapter 5 is all about patterns using these... they seem complicated.

    In theory with ØMQ sockets, it does not matter which end connects, and which end 
    binds. However in practice there are undocumented differences that I'll come to later. 
    For now, bind the PUB and connect the SUB, unless your network design makes that 
    impossible.

If a publisher has no connected subscribers, then it will simply drop all messages.
must set the SUBSCRIBE sockopt

We might just subscribe to everything, and req the things we want. Seems cleaner, and less zmq
specific. But, we could use the zmq trick, too. Seems better suited to multiple dynamic subscribers.

Broker binds XPUB/XSUB, and PUB/SUB endpoints connect to it.

Why: the SUB socket option sends a special msg saying what you subscribe to, so if you want to
proxy PUB/SUB, you need XPUB/XSUB.

Can use a message envelope, by sending msgs as multipart (key, data), it allows matching 
against only key.

TODO what does a PUB multicast URI look like?

TODO use czmq, it has streq() and a hash datastructure, and formatted msg writing...

# PUSH/PULL

This is one-of-many delivery. It doesn't drop, and it blocks on the HWM.


## REQ/REP

Broker binds ROUTER/DEALER, and REQ/REP endpoints connect to it.

Why: you can't do multiple sends in a row from a REQ to a REP, its an error, so it makes it
hard if you have multiple REP connections you are proxing across to multiple REPs. ROUTER will
prepend to msgs info about where the REP should go back to, and the ROUTER/DEALERs know how
to understand this, and make sure that while any REP server can handle a REQ, the REP goes
back to the requestor.

rrbroker.c is example of this pattern.

See "chapter 3, advanced req/reply patterns"



## zmq proxy

NOTE the core loop is factored out into zmq proxy(), also, that allows a tap... so copies
of everything go somewhere else. Use a PAIR and a thread for the tap, espresso pattern.



# ROUTER 

Can do multiple recv on router (internally, only one req can be outstanding for each client).

TODO above note is important, verify it is correct!

This means that for the Agent, if multiple DMs could connect, we could use a ROUTER so we could
have a single socket and service the DMs in parallel. mtserver.c is an example.

You can do ROUTER/ROUTER, also. See Freelance pattern in chapter 4, and peer-to-peer in chapter 8.

ZMQ-ROUTER-MANDATORY, can set that on the ROUTER socket and then you provide an unroutable
identity on a send call, the socket will signal an EHOSTUNREACH 

TODO handle this specific error specially in broker, or have broker throw-away. I think the latter
is better if we have end-to-end reliability. See the guide 
<http://zguide.zeromq.org/page:all#toc91>:

        What is the very minimum we need to do to handle dead or 
        blocked workers? Turns out, it's surprisingly little. We 
        already have a retry mechanism in the client. So using the 
        load-balancing pattern will work pretty well. This fits 
        with ØMQ's philosophy that we can extend a peer-to-peer 
        pattern like request-reply by plugging naive proxies in 
        the middle.

# DEALER

For DEALER, similar case, you can do multiple sends, they will be queued across the 0..N connections
to REP sockets that it has. It could be used to queue up multiple sends, if you wanted.

You can do DEALER/DEALER, to asynch send lots of msgs from server to client. Sounds
like SUB/PUB would be better.


# PAIR/PAIR

Used for signalling between threads? Hm?

One-to-one, and non-lossy, and don't reconnect.

Works over tcp?


# I/O  threads

DM might want to use this:

    zmq_ctx_set (context, ZMQ_IO_THREADS, io_threads);

WTF? "It manages these queues carefully to ensure processes don't run out of memory, overflowing to disk when 
 appropriate."


High water marks, HWM, are in msg parts.

HWM will cause REQ to block... what does that mean for the DM? Can send sockets be set non-blocking?



# multipart

Each part is delivered as a single msg, but either all or none are delivered.


TODO 0 in envelope... do we ever see it in the API? can I confirm presence with wireshark?
  I would expect REQ(A)toROUTER to get A,0,Msg - this is what Figure 28 says <http://zguide.zeromq.org/page:all#toc55>,
  but the python and C code didn't look like that... what's up?
  - I think what's happening is the src msg is coming from a router, which doesn't add the
    framing... it means that the components are interoperable with REQ sockets, which
    always add the 0, or REP sockets, which strip up until the 0, see note
    in <http://zguide.zeromq.org/page:all#toc71>:


TODO Note that it is legal to both bind a socket to an endpoint and connect it to other endpoints.

# Vortex/BEEP?

Benchmark to compare?

    zmq_msg_init_data (&message, "KILL", 5);

Breaks his "don't send NUL" rule.

