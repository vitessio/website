---
title: cp
series: zk
---
## zk cp



```
zk cp <src> <dst> [flags]
```

### Examples

```
zk cp /zk/path .
zk cp ./config /zk/path/config

# Trailing slash indicates directory
zk cp ./config /zk/path/
```

### Options

```
  -h, --help   help for cp
```

### Options inherited from parent commands

```
      --topo-zk-auth-file string        auth to use when connecting to the zk topo server, file contents should be <scheme>:<auth>, e.g., digest:user:pass. When set, znodes created by Vitess are accessible only to the authenticated identity; when unset, they are created with a world:anyone ACL
      --topo-zk-base-timeout duration   zk base timeout (see zk.Connect) (default 30s)
      --topo-zk-max-concurrency int     maximum number of pending requests to send to a Zookeeper server. (default 64)
      --topo-zk-tls-ca string           the server ca to use to validate servers when connecting to the zk topo server
      --topo-zk-tls-cert string         the cert to use to connect to the zk topo server, requires topo-zk-tls-key, enables TLS
      --topo-zk-tls-key string          the key to use to connect to the zk topo server, enables TLS
```

### SEE ALSO

* [zk](../)	 - zk is a tool for wrangling zookeeper.

