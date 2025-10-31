Example usage for Keenetic running 4.3

1. You have to init your keenetic router with OPKG as described in official docs.
2. After that go to shell and create folder for dns-proxy 
`mkdir -p /opt/home/dns-proxy`
3. Upload dns-proxy binary corresponding for your router cpu arch (mipsle or modern aarch64) to that folder `/opt/home/dns-proxy` with Keenetic Web GUI (look into Application storage)
4. Now go back to shell. Edit new file for init.d autostart service `/opt/etc/init.d/S99dnsproxy`
```
#!/bin/sh

ENABLED=yes
PROCS=dns-proxy
ARGS="--config /opt/home/dns-proxy/config.yaml --log /opt/tmp/dns-proxy.log --pid /opt/var/run/dns-proxy.pid"
PREARGS=""
DESC=$PROCS
PATH=/opt/sbin:/opt/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/home/dns-proxy
```

You can optionally add there env GOMAXPROCS to limit max amount of threads. I.e. `GOMAXPROCS=4`

5. Then make the file executable:
 `chmod +x /opt/etc/init.d/S99dnsproxy`

6. Let's configure dns-proxy with editing `/opt/home/dns-proxy/config.yaml`

```
listen: "0.0.0.0:53"

primary:
  host: "192.168.0.100:53"
  down_ttl: "5m"

fallback:
  - host: "85.21.192.5:53"
  - host: "213.234.192.7:53"
  - host: "78.88.8.8:53"
```
Explanation:
* `listen` - network interface and port to serve
* `down_ttl` - amount of time to skip primary DNS destination server after failure while sending requests to secondary DNS servers
* `fallback` - list of servers to proxy dns requests while primary one is considered as failed and down.

7. Try to start service:
`/opt/etc/init.d/S99dnsproxy start`