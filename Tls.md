openssl ciphers -s -v ; to print ciphers by ciphersuite spec

try mkcert:
- https://github.com/FiloSottile/mkcert#installation

tls test utility:
- https://github.com/drwetter/testssl.sh


# TLS1.3

- Notes on API changes: https://wiki.openssl.org/index.php/TLS1.3
- Handshake walk-through:
  - https://tls.ulfheim.net/
  - https://tls13.ulfheim.net/
- openssl non-blocking tutorial: https://www.linuxjournal.com/article/5487

indutny wants to remove server session callbacks altogether, but then replace
them with sync callbacks. I think that's a bad idea, remove it or leave it, but
don't replace it with something that is broken-by-design (aka sync).
- https://github.com/nodejs/node/pull/5774
- https://github.com/nodejs/node/issues/1462



Notes and links:
$ openssl s_client  [-reconnect]  [-no_ticket] [-port P] [-connect host:port]

- https://blog.twitter.com/engineering/en_us/a/2013/forward-secrecy-at-twitter.html
- https://blog.filippo.io/we-need-to-talk-about-session-tickets/
- https://blog.twitter.com/engineering/en_us/a/2013/forward-secrecy-at-twitter.html
- https://www.theregister.co.uk/2018/10/19/tls_handshake_privacy/
- https://github.com/nodejs/node/issues/1462#issuecomment-94378792
- https://strongloop.com/strongblog/improve-the-performance-of-the-node-js-https-server/
- https://vincent.bernat.ch/en/blog/2011-ssl-session-reuse-rfc5077


