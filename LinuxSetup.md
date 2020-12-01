# Linux Setup

## Fix DNS!

- https://wiki.archlinux.org/index.php/Domain_name_resolution#Hostname_lookup_delayed_with_IPv6
- http://philippecloutier.com/blogpost28-dig-1-and-other-DNS-clients-sometimes-taking-5-seconds-to-return-the-results-of-a-local-query

```
nmcli connection show
nmcli con mod “Wired connection 1” \
ipv4.dns-options “single-request-reopen” \
ipv6.dns-options “single-request-reopen”
sudo systemctl restart NetworkManager
```
- https://robert.penz.name/902/slow-dns-resolving-with-linux-systems-against-windows-dns-server/

```
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
```
- https://itsfoss.com/disable-ipv6-ubuntu-linux/
  - made the gifs on the page show up instantly, weird, but no change
    to dns


