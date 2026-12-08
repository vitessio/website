---
title: watch
series: zk
---
## zk watch

Watches for changes to nodes and prints events as they occur.

```
zk watch <path> [flags]
```

### Examples

```
watch /zk/path
```

### Options

```
  -h, --help   help for watch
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

