# luasocket TODO

- <https://github.com/SierraWireless/luasched/tree/master/c/socket>
- <http://www.strlen.de/notes/ipv6.txt>
- getserv() APIs, standalone, and integrated into APIs?
- getpeername isn't supported for unix sockets
- can getaddrinfo work for unix domain sockets?
- getpeername isn't using socket\_strerror:

        @@ -238,7 +258,7 @@ int inet_meth_getpeername(lua_State *L, p_socket ps, int family)
                     char name[INET6_ADDRSTRLEN];
                     if (getpeername(*ps, (SA *) &peer, &peer_len) < 0) {
                         lua_pushnil(L);
        -                lua_pushstring(L, "getpeername failed");
        +                lua_pushstring(L, "getpeername failed"); /* why not socket_strerror(errno)? */
                         return 2;
                     } else {
                         inet_ntop(family, &peer.sin6_addr, name, sizeof(name));
        

