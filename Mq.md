- apache kafka
- dnode

# Beanstalkd

- [home](http://kr.github.io/beanstalkd/)

A work-queue implementation, nodefly was using it.

# IronMQ

- [home](http://www.iron.io/)

Enterprisy...?

# AmazonSQS

# Redis

# MQTT

- https://github.com/adamvr/MQTT.js

# amino

- https://github.com/amino/amino

Amino is a toolkit for building clusterable, fault-taulerant apps in Node.js.

Features:

Two robust communications patterns bundled: publish/subscribe and service/request


# Vert.x

- [home](http://vertx.io/api/java/api/org/vertx/java/core/eventbus/EventBus.html)

Messages are json objects.

Can only register handlers for exact address matches, it seems, so subscribing
to this.* to get this.that and this.something isn't possible.

- pub/sub: publish(string address, json): sent to all handlers registered on the address

- rpc/task-queue: send(string address, json[, Handler reply]): sent to one of the
handlers registered on the address (round-robin), with optional reply handler


# Hook.io

- [home](https://npmjs.org/package/hook.io)
- [mirror](https://github.com/MangoRaft/hook.io)

From nodejitsu?

Github repos all seem to have dissapeared, npm site is up

# http://faye.jcoglan.com/


# STOMP

- [home](http://stomp.github.io/)

A simple protocol to message queues. Might be worth looking at,
because it might essentially be a description of a "GCD" message
queue API.

Stomp for:

- [rabbit mq](https://www.rabbitmq.com/stomp.html)
- [active mq](http://activemq.apache.org/stomp.html)

- looks ok, [stomp-client](https://github.com/easternbloc/node-stomp-client)
- no, [node](https://github.com/kates/node-stomp), no package, 6 commits, 3 years old
- no, [stomp-js](https://github.com/benjaminws/stomp-js), he is
[rewriting](https://github.com/benjaminws/stomp-js-new), does not look like a
serious developer


## Protocol

SEND, /queue/NAME, /topic/NAME
- content-type

SUBSCRIBE
- ack: auto (none), client (windowed), client-individual (selective)
- id

UNSUBSCRIBE

Transactions!

DISCONNECT, graceful shutdown, wait for RECEIPT
- receipt: ID

MESSAGE:




## stomp-client

Test timeout, connection to a closed port. Comments in https://github.com/easternbloc/node-stomp-client/issues/5 make no sense.




# ActiveMQ

- [stomp notes](http://activemq.apache.org/stomp.html)

Suports STOMP 1.1.

Queues and topics, topics dot-seperated? Not namespaced by exchange? May need to remove pub/sub "queue" name.

No content-type? Need to use transformers? Why does broker care the data type?

What is the JMSType/type: field?

Message ordering, wtf?

Debugging, yeah!

- [amqp notes](http://activemq.apache.org/amqp.html)

Supports AMQP 1.0. That means node-qpid might be a viable binding for talking
to it.

- [openwire and MQTT](http://activemq.apache.org/how-does-activemq-compare-to-amqp.html_




# Qpid Proton

Cross-language AMQP *1.0* (incompatible with AMQP 0.9.1) library for C, java,
and bindings to python, ruby, etc.

However, looks like there might be C++ client support for 0.9.1 in older
releases, https://cwiki.apache.org/qpid/amqp-compatibility.html

- [home](http://qpid.apache.org/proton/)
- [node binding](https://github.com/pofallon/node-qpid), tested against AMQ, as well as rabbitmq
- [empty proton-js github project](https://github.com/rgodfrey/proton-js)

Has a perftest client, that will load an AMQP exchange, could use to bench sl-mq.

# Redis Pub/Sub API Summary

Subscribe: to topics identified by string
Publish: to topics

Psubscribe: pattern subscription, using glob-style patterns
- * shown in docs, maybe ?, maybe full shell globbing?

Looks like . seperated words are customary.

This seems like a sub-set of AMQP, so if API makes purpose clear (pub/sub, task
queue, etc.), a redis adapter could support pub/sub subset of API.


# Rabbit MQ API Summary

Derived from the [tutorials](http://www.rabbitmq.com/getstarted.html), and
[concepts](http://www.rabbitmq.com/tutorials/amqp-concepts.html).

connection - BlockingConnection(host, port?)
channel = connection.channel()
connection.close()

channel.queue_declare() - create a queue, idempotent
- queue name, a string, or none for a random queue name
- durable? whether queue is persisted (to disk, through server restarts)
  - NOT whether msgs are persisted!
- exclusive: whether to delete queue after we disconnect


channel.basic_consume() - start consuming from a queue
- callback => channel, method, properties, body
  - properties, from basic_publish, the reply_to for example can
    be used to basic_publish a response to a request
- queue name
- no_ack: on/off, allows msgs to be acked to allow redelivery if not
  completely processed

channel.basic_ack()
- delivery_tag, echo back method.delivery_tag

channel.start_consuming() - as it says

channel.basic_publish()
- routing_key = queue name
- body = msg
- properties.deliver_mode: persistent/not persistent
  - also needs the queue to be durable
- properties.reply_to = queue object from a declared queue
- properties.correlation_id, for req/rsp correlation

channel.basic_publish()
- properties.delivery_mode: 2 is make message persistent acros restarts

basic_qos()

- prefetch_count, how many msgs will be delivered to a consumer, a mechanism
  of flow control to get better load balancing of msg delivery


DEFN: exchange, the queue distribution algorithm (all queues, etc...)

channel.exchange_declare()
- name
- type
  - fanout: to all queues bound to exchange
  - direct: to all queues with a matching routing key
  - topic: like direct, but with wildcards in . seperated words:
    - use * for single word wildcard, and
    - #, for multiple word wildcard
  - headers: TODO ??


channel.queue_bind(): attach a q to an exchange
- exchange, name of exchange
- queue, name of queue to bind to the exchange
- routing_key, unused with fanout, used with direct and topic

Can call multiple times to bind queue in multiple ways to multiple
exchanges.



Patterns:

- work queue (acknowledged/unacknowledged)
- pub/sub (patterns)
- rpc (request/response)

## pub/sub

topics are dot-seperated words (a.b.c)

topic patterns match topics exactly, or with:

- `#`, exactly one word
- `*`, zero or more words

NOTE - might want to support simpler syntax, and convert to this one

publish:

- create connection
- x exchange_declare: exchange=NAME, type="topic"
- x basic_publish: exchange=NAME, routing_key=TOPIC
- close?

subscribe:

- x create connection
- x exchange_declare: exchange=NAME, type="topic"
- x queue_declare: name='' (auto-create), exclusive=true
- x queue_bind: exchange=NAME, queue=q.name, routing_key=PATTERN
- ? basic_consume: queue=q.name, no_ack=true
- ? start_consuming

node-amqp:

	c.exchange(NAME, {autoDelete:true, type:'topic'}, cb)
	exchange.publish(TOPIC, msg)
	exchange.close()?

	c.queue('', {exclusive:true}, cb)
	q.bind(NAME, PATTERN) => .on('queueBindOk', ...)



# node-amqp

https://github.com/postwait/node-amqp

Looks useable, at a quick glance, it exposes all the API I saw in the tutorial.

Following two projects are based on it, plus a few others. Seems to be the one to use.

https://gist.github.com/TooTallNate/848444


# node-amqp-dsl

Wrapper around node-amqp, arguably with a nicer API.

https://github.com/FGRibreau/node-amqp-dsl

# rabbit.js

http://github.com/squaremo/rabbit.js

A node module, on top of "node-amqp" module, with an API that looks a bit like zmq:

- PUB/SUB
- PUSH/PULL
- REQ/REP

Actually, these are different names (and different semantics as to durability),
for the AMQP work queue, pub/sub, and rpc patterns.


