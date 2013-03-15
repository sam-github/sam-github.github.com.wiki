# libnet TODO

- merge debian-patch-00?

~/w/libnet % git cherry unstable debian-patch-00
+ ad4783c43694d1141bc0f5df16c95e7a20aaaa4f
+ 693c656a6370a71c74a57f2abcf8f0411b7dbdca

- isic: see what the deal is
- next release: 1.2, remove deprecated functions and macros
- remove libnet-types.h
- make top-level instructions for building
- move lua into its own project
- prove ref to <total_size> in <libnet_build_icmpv4> (and elsewhere?) is a bug, and fix
- make a home page like isic.sourceforge.net
- isic: make it not do memory overruns, either patch upstream, or figure
  out what it does
- build functions: make them auto-calculate the length
- Rework the internal data structures, they have so much redundancy in their
  internal linking that keeping them correct as pblocks get updated isn't
  possible. Specifically, get rid of <ip_offset> and <h_len>, and have pblocks
  find information they need from upper/lower layers when they are coalesced.
- make a pcap device
- do a replace on getifaddrs
- replace check for endianness with byte-order-independent code:
  <http://commandcenter.blogspot.ca/2012/04/byte-order-fallacy.html>, particularly,
  <libnet_build_stp.c>

