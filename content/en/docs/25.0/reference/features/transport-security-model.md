---
title: Transport Security Model
weight: 12
aliases: ['/docs/user-guides/transport-security-model/','/docs/reference/transport-security-model/']
---

Vitess exposes a few RPC services and internally uses RPCs. These RPCs can optionally utilize secure transport options to use TLS over the gRPC HTTP/2 transport protocol. This document explains how to use these features. Finally, we briefly cover how to secure the MySQL protocol transport to VTGate.

## Overview

The following diagram represents all the RPCs we use in a Vitess cluster via gRPC:

![Vitess Transport Security Model Diagram](../../img/vitesstransportsecuritymodel.png)

There are two main categories:

* Internal RPCs: They are used to connect Vitess components.
* Externally visible RPCs: They are used by the app to talk to Vitess. Note that it is not necessary to use this gRPC interface. It is still possible to instead use the MySQL protocol to VTGate, which is not covered in this document.

A few features in the Vitess ecosystem depend on authentication including Caller ID and table ACLs.

## Caller ID

Caller ID is a feature provided by the Vitess stack to identify the source of queries. There are two different Caller IDs:

* Immediate Caller ID: It represents the secure client identity when it enters the Vitess side:
  - It is a single string representing the user connecting to Vitess (VTGate).
  - It is authenticated by the transport layer used.
  - It can be used by the Vitess TableACL feature.
* Effective Caller ID: It provides detailed information on the individual caller process:
  - It contains more information about the caller: principal, component, and sub-component.
  - It is provided by the application layer.
  - It is not authenticated.
  - It is exposed in query logs. Enabling it can be useful for debugging issues like the source of a slow query.

## gRPC Transport

### gRPC Encrypted Transport

When using gRPC transport, Vitess can use the usual TLS security features. Please note that familiarity with TLS is necessary here:

* Any Vitess server can be configured to use TLS with the following command line parameters:
  - `--grpc-cert`, `--grpc-key`: server cert and key to use.
  - `--grpc-ca` (optional): client cert chains to trust. If specified, the client must then use a certificate signed by one of the CA certs in the provided file.
* A Vitess go client can be configured with symmetrical parameters to enable
  TLS:
  - `--[vtgate|tablet]_grpc_ca`: list of server cert signers to trust. I.E. the client will only connect to servers presenting a cert signed by one of the CAs in this file.
  - `--[vtgate|tablet]_grpc_server_name`: common name of the server cert to trust. Instead of the hostname used to connect or IP SAN if using an IP to connect.
  - `--[vtgate|tablet]_grpc_cert`, `--[vtgate|tablet]_grpc_key`: client side cert and key to use in cases when the server requires client authentication.
  * Other clients can take similar parameters, in various ways. Please view each client's parameters for more information.

With these options, it is possible to use TLS-secured connections for all parts of the gRPC system. This enables the server side to authenticate the client, and/or the client to authenticate the server.

This is not enabled by default, as usually the different Vitess servers will run on a private network. It is also important to note, that in a Cloud environment, for example, usually all local traffic is already secured between VMs.

### Options for vtctld

  | Name | Type | Definition |
| :-------- | :--------- | :--------- |
| --tablet-grpc-ca | string | the server ca to use to validate servers when connecting |
| --tablet-grpc-cert | string | the cert to use to connect |
| --tablet-grpc-key  | string | the key to use to connect |
| --tablet-grpc-server-name  | string | the server name to use to validate server certificate |
| --tablet-manager-grpc-ca  | string | the server ca to use to validate servers when connecting |
| --tablet-manager-grpc-cert  | string | the cert to use to connect |
| --tablet-manager-grpc-key  | string | the key to use to connect |
| --tablet-manager-grpc-server-name  | string | the server name to use to validate server certificate |
| --throttler-client-grpc-ca  | string | the server ca to use to validate servers when connecting |
| --throttler-client-grpc-cert | string | the cert to use to connect |
| --throttler-client-grpc-key  | string | the key to use to connect |
| --throttler-client-grpc-server-name  | string | the server name to use to validate server certificate |
| --vtgate-grpc-ca  | string | the server ca to use to validate servers when connecting |
| --vtgate-grpc-cert | string | the cert to use to connect |
| --vtgate-grpc-key  | string | the key to use to connect |
| --vtgate-grpc-server-name  | string | the server name to use to validate server certificate |

### Options for vtgate

  | Name | Type | Definition |
| :-------- | :--------- | :--------- |
| --tablet-grpc-ca | string | the server ca to use to validate servers when connecting |
| --tablet-grpc-cert | string | the cert to use to connect |
| --tablet-grpc-key  | string | the key to use to connect |
| --tablet-grpc-server-name  | string | the server name to use to validate server certificate |

### Options for vttablet

  | Name | Type | Definition |
| :-------- | :--------- | :--------- |
| --binlog-player-grpc-ca | string | the server ca to use to validate servers when connecting |
| --binlog-player-grpc-cert | string | the cert to use to connect |
| --binlog-player-grpc-key  | string | the key to use to connect |
| --binlog-player-grpc-server-name  | string | the server name to use to validate server certificate |
| --tablet-grpc-ca | string | the server ca to use to validate servers when connecting |
| --tablet-grpc-cert | string | the cert to use to connect |
| --tablet-grpc-key  | string | the key to use to connect |
| --tablet-grpc-server-name  | string | the server name to use to validate server certificate |
| --tablet-manager-grpc-ca  | string | the server ca to use to validate servers when connecting |
| --tablet-manager-grpc-cert  | string | the cert to use to connect |
| --tablet-manager-grpc-key  | string | the key to use to connect |
| --tablet-manager-grpc-server-name  | string | the server name to use to validate server certificate |

### Certificates and Caller ID

Additionally, if a client uses a certificate to connect to Vitess (VTGate) via gRPC, the common name of that certificate is passed to vttablet as the Immediate Caller ID. It can then be used by table ACLs to grant read, write or admin access to individual tables. This should be used if different clients should have different access to Vitess tables.

### Static Authentication

In addition to TLS client certificates, the gRPC server can authenticate clients using static username/password credentials. To enable this, set `--grpc-auth-mode=static` and point `--grpc-auth-static-password-file` at a JSON file listing the authorized users. A client then presents its username and password to the gRPC server, which validates them against the entries in that file. Note that this static gRPC auth plugin is distinct from the static authentication used for the MySQL protocol to VTGate; the two use separate credentials files and formats.

The credentials file is a JSON array of entries. Each entry contains a `Username` and either a plaintext `Password` or a hex-encoded `CachingSha2Password` hash. A single file can mix plaintext and hashed entries:

```json
[
  {
    "Username": "user1",
    "Password": "plaintext_password"
  },
  {
    "Username": "user2",
    "CachingSha2Password": "*49bbd275dd4bfb1170ced93e839a8ec1d5b86eab6acb0842502130a31702390d"
  }
]
```

Storing plaintext passwords on disk is discouraged outside of test environments. Instead, set `CachingSha2Password` to the hex-encoded `SHA256(SHA256(password))` of the user's password, with an optional leading `*`. This is the same format as the `CachingSha2Password` field used by the MySQL protocol's static auth server, so a single stored credential value can authenticate a user on both the MySQL and gRPC endpoints, and hashes that operators already manage for `caching_sha2_password` can be copied verbatim. The hash value is case-insensitive, and the leading `*` is optional.

You can generate a `CachingSha2Password` hash by applying `SHA256` to the cleartext password string twice, for example in MySQL for the cleartext password `password`:

```mysql
mysql> SELECT UPPER(SHA256(UNHEX(SHA256("password")))) as hash;
+------------------------------------------------------------------+
| hash                                                             |
+------------------------------------------------------------------+
| 73641C99F7719F57D8F4BEB11A303AFCD190243A51CED8782CA6D3DBE014D146 |
+------------------------------------------------------------------+
1 row in set (0.01 sec)
```

When an entry sets both `Password` and `CachingSha2Password`, the hash takes precedence and the plaintext `Password` is ignored. Hashes are validated when VTGate starts, so an invalid hex string or a value that is not a valid SHA256 digest causes startup to fail.

When the static auth plugin is in use, the `grpc-use-static-authentication-callerid` flag copies the authenticated username into the Immediate Caller ID, which can then drive table ACLs as described above.

### Caller ID Override

In a private network, where TLS security is not required, it might still be desirable to use table ACLs as a safety mechanism to prevent a user from accessing sensitive data. The gRPC connector provides the `grpc_use_effective_callerid` flag for this purpose: if specified when running vtgate, the Effective Caller ID's principal is copied into the Immediate Caller ID, and then used throughout the Vitess stack.

**Important**: This is not secure. Any user code can provide any value for the Effective Caller ID's principal, and therefore access any data. This is intended as a safety feature to make sure some applications do not misbehave. Therefore, this flag is not enabled by default.

Another way to customize the immediateCallerID is to set the `grpc-use-static-authentication-callerid` flag on vtgate, which is only effective if you're using the static authentication plugin with vtgate. In this case, the username from the current authenticated session to vtgate is copied over as the Immediate Caller ID, and used throughout the Vitess stack.

### Example

For a concrete example, see [encrypted_transport_test.go](https://github.com/vitessio/vitess/blob/main/go/test/endtoend/encryption/encryptedtransport/encrypted_transport_test.go) in the source tree.

It first sets up all the certificates, some table ACLs, and then uses the golang client to connect with TLS. It also exercises the `grpc_use_effective_callerid` flag, by connecting without TLS.

## MySQL Transport to VTGate

To get VTGate to support TLS use the `--mysql-server-ssl-cert` and `--mysql-server-ssl-key` VTGate options. To require client certificates, you can set `--mysql-server-ssl-ca`, containing the CA certificate you expect the client TLS certificates to be verified against.

Finally, if you want to require all VTGate clients to only be able to connect using TLS, you can use the `--mysql-server-require-secure-transport` flag.

## TLS Version

Every TLS connection that Vitess configures requires TLS 1.3 by default. Vitess is built with Go, which offers hybrid post-quantum key exchange (`X25519MLKEM768`) by default. Go offers it only in TLS 1.3. The hybrid combines classical X25519 with ML-KEM, so session keys stay secret unless both are broken. TLS 1.2 has only classical key exchange, so an attacker who records TLS 1.2 traffic now could decrypt it later.

The requirement covers these connections:

* gRPC between Vitess components, and gRPC clients such as `vtctldclient`
* VTGate's MySQL protocol listener
* Connections from Vitess to MySQL, including external connections
* VTGate's connection to the LDAP authentication server
* The etcd and ZooKeeper topology server clients
* The S3 backup storage client, including the AWS STS or SSO calls it makes for web-identity, AssumeRole, or SSO credentials
* VTAdmin's experimental passthrough to tablets' `/debug/vars`, whose `--http-tablet-url-tmpl` uses `https` by default
* MySQL replication over TLS, which Vitess configures with `SOURCE_TLS_VERSION = 'TLSv1.3'`, or `MASTER_TLS_VERSION` before MySQL 8.0.26

gRPC, the topology server clients, the S3 client, VTAdmin's passthrough, and MySQL replication always require TLS 1.3. The S3 client and VTAdmin's passthrough also use TLS 1.3 to reach a proxy with an `https://` URL in `HTTPS_PROXY` or `HTTP_PROXY`.

### Minimal TLS Version Settings

These settings set the minimal TLS version for the MySQL and LDAP connections. Each defaults to `TLSv1.3`:

* `--mysql-server-tls-min-version`, for VTGate's MySQL protocol listener
* `--db-tls-min-version`, for connections from Vitess to MySQL
* `tlsMinVersion` in the vttablet config file that `--tablet-config` names, including the setting of each external connection
* `LdapTLSMinVersion` in the [LDAP configuration](../../../user-guides/configuration-advanced/ldap_auth/)

`TLSv1.0` and `TLSv1.1` are errors:

* VTGate fails to start when `--mysql-server-tls-min-version` names one and its MySQL listener uses TLS, or when `LdapTLSMinVersion` names one.
* vttablet, vtcombo, vtbackup, `mysqlctl`, and `mysqlctld` fail to start when `--db-tls-min-version` names one and their MySQL connection settings enable TLS. vttablet also fails to start when `tlsMinVersion` names one for a connection that uses TLS.
* A clone over TLS (`--db-clone-use-ssl`, on by default) fails when the setting names one. Vitess checks the setting before the clone changes the recipient's `mysqld`.

### Deprecated TLS 1.2 Opt-Out

Some MySQL and LDAP peers can't use TLS 1.3 yet. Examples are a MySQL 5.7 server built with OpenSSL that VReplication imports from, and Active Directory on Windows Server 2019. For these peers, set the minimal TLS version setting that covers their connections to `TLSv1.2`. Version 25 still accepts `TLSv1.2`, but the value is deprecated. Version 26 removes it, and a process that still sets `TLSv1.2` for a connection that uses TLS will then fail to start. Move these peers to TLS 1.3 before you upgrade to v26.

`TLSv1.2` lowers the floor only for the connections its setting covers. A peer that supports TLS 1.3 still negotiates TLS 1.3, and the post-quantum key exchange when it supports ML-KEM. Only a peer without TLS 1.3 falls back to TLS 1.2 and its classical key exchange.

When a setting that a process uses with TLS names `TLSv1.2`, the process logs a deprecation warning at startup, not on each connection. VTGate also logs one when it loads the LDAP configuration, and vttablet and vtbackup log one when they clone over TLS. When the replication user's connection uses TLS, the process also warns that the setting doesn't apply to MySQL replication.

The opt-out doesn't apply to gRPC, the topology server clients, the S3 client, VTAdmin's passthrough, or MySQL replication. It also doesn't change the `tls_version` that the bundled `my.cnf` files set. You control both ends of those connections.

### MySQL Server Configuration

The bundled `my.cnf` files for MySQL 8.0.26 and later set `tls_version = TLSv1.3`, so `mysqld` accepts only TLS 1.3 on TCP connections. That includes replicas and clients that connect to `mysqld` directly, even ones that never configured TLS. MySQL enables TLS by default. A client in its default `PREFERRED` mode doesn't fall back to an unencrypted connection when the TLS handshake fails.

An existing tablet's `mysqld` gets the setting when the v25 `mysqlctld` starts, because `mysqlctld` regenerates `my.cnf` from its bundled template before it starts `mysqld`. That doesn't happen when `--mysqlctl-mycnf-template` or a `make_mycnf` hook supplies the template. `mysqlctl reinit_config` also regenerates `my.cnf`, with a new `server_id`, and the setting takes effect when `mysqld` next restarts.

A server running MySQL 8.0.26 or later lacks TLS 1.3 when it's built against OpenSSL older than 1.1.1. With the bundled `tls_version`, that server offers no TLS. MySQL clients other than Vitess connect to it unencrypted in `PREFERRED` mode. Vitess's own TCP connections in `preferred` mode still ask for TLS and fail, as do clients that require TLS. To set a different `tls_version` for that server, put it in a file named in `EXTRA_MY_CNF`.

The bundled `my.cnf` files for MySQL 5.7, MySQL 8.0 before 8.0.26, and MariaDB leave `tls_version` unset. Those versions may lack TLS 1.3.

### Peers That Must Support TLS 1.3

A peer that can't negotiate TLS 1.3 fails the TLS handshake, unless the deprecated `TLSv1.2` opt-out covers its connection. Before you upgrade, confirm that each of these peers supports and enables TLS 1.3:

* MySQL clients of VTGate. A MySQL driver can't connect over TLS when its TLS library lacks TLS 1.3. OpenSSL 1.0.x and the TLS stack of Windows Server 2019 are examples. To find these clients, watch the `MysqlServerConnCountByTLSVer` gauge (`vtgate_mysql_server_conn_count_by_tls_ver` in Prometheus) on every VTGate, over a period that covers periodic jobs. v24 also exports it. Clients whose connections appear under `TLS10` or `TLS11` will fail to connect. Clients under `TLS12` need `--mysql-server-tls-min-version=TLSv1.2` until they move to TLS 1.3.
* MySQL servers that Vitess connects to, including unmanaged ones. MySQL 5.7, MySQL 8.0 before 8.0.16, and any MySQL built against OpenSSL older than 1.1.1 lack TLS 1.3. Vitess connects to them over TLS only with `--db-tls-min-version=TLSv1.2`, or `tlsMinVersion: TLSv1.2` for an external connection. The `preferred` SSL mode doesn't fall back to an unencrypted connection when the handshake fails, so without the opt-out, a tablet that uses `--db-ssl-mode=preferred` can't connect to such a server over TCP.
* Each source and replica `mysqld`, for replication over TLS. The opt-out doesn't cover replication, so replication over TLS fails when the source or the replica lacks TLS 1.3. vttablet sets `SOURCE_TLS_VERSION` whenever it configures replication, such as at a reparent, a VTOrc repair, or a restore. Unless `--disable-active-reparents` is set, it also does so each time a replica's vttablet starts. vttablet starts normally, and the replica's IO thread reports the handshake error. Replicas can stop replicating as you upgrade their vttablets. With semi-sync, the primary's writes then block once too few replicas are left to acknowledge them. Move these servers to TLS 1.3 before you upgrade vttablet.
* Clients and replicas that connect directly to a `mysqld` that uses the bundled `my.cnf` over TCP.
* The LDAP server, or set `LdapTLSMinVersion` to `TLSv1.2`.
* S3-compatible object stores, and the STS or SSO endpoint behind S3 web-identity, AssumeRole, or SSO credentials.
* Any HTTPS endpoint that VTAdmin's `--http-tablet-url-tmpl` points at.
* Proxies with an `https://` URL that the S3 client or VTAdmin's passthrough use.
* etcd. A server started with `--tls-max-version=TLS1.2` can't accept TLS 1.3.
* ZooKeeper. Before version 3.9, ZooKeeper enables only TLS 1.2 by default. Set `ssl.protocol=TLSv1.3`, or add `TLSv1.3` to `ssl.enabledProtocols`, before you upgrade Vitess.

### Connections Outside the Requirement

The TLS 1.3 requirement doesn't cover these connections:

* The GCS, Azure Blob, Ceph, and Consul clients, the Vault clients behind `--db-credentials-vault-*` and `--mysql-auth-vault-*`, the OpenTelemetry trace exporter, and the OpenTSDB stats client. They keep their libraries' TLS settings, which allow TLS 1.2.
* MariaDB replication, which has no per-channel TLS version option.
* `CLONE INSTANCE ... REQUIRE SSL`, which uses whatever the donor's `tls_version` allows.

Vitess doesn't require a post-quantum key exchange group. A TLS 1.3 connection to a peer without ML-KEM, such as a `mysqld` linked against OpenSSL older than 3.5, uses classical X25519 key exchange.

### Downgrading a Replica

A replica keeps `SOURCE_TLS_VERSION = 'TLSv1.3'` after you downgrade Vitess to v24, which doesn't set it. To clear the setting, stop the replica's IO thread, then run `CHANGE REPLICATION SOURCE TO SOURCE_TLS_VERSION = ''`. Before MySQL 8.0.23, run `CHANGE MASTER TO MASTER_TLS_VERSION = ''` instead.

## Certificate Revocation Lists (CRLs)

Vitess uses a configured certificate revocation list (CRL) to reject certificates that an operator has revoked before they expire. A CRL is a signed list of certificates that their issuer has invalidated ahead of their scheduled expiry. When Vitess loads one, Vitess refuses any TLS connection whose certificate chain contains a revoked certificate. This section covers configuring Vitess to enforce a CRL, not generating, distributing, or rotating the CRL itself, and it assumes familiarity with the TLS and CA/certificate-chain concepts covered earlier on this page. With a CRL in place, a certificate you revoke stops being accepted, on new and resumed connections alike.

### CRL Flags

You configure a CRL by pointing the `*-crl` flag for the component and transport you are securing at a CRL file: `--grpc-crl`, `--mysql-server-ssl-crl`, `--vtgate-grpc-crl`, `--tablet-grpc-crl`, `--vtctld-grpc-crl`, `--tablet-manager-grpc-crl`, and `--binlog-player-grpc-crl`. Each is paired with the corresponding `-ca` flag — for example, `--grpc-crl` with `--grpc-ca`, and `--vtgate-grpc-crl` with `--vtgate-grpc-ca` — which supplies the CA that the revocation check builds and validates chains against.

### Enforcement Scope

A configured CRL is checked on every connection: in every SSL mode (`preferred`, `required`, `verify_ca`, and `verify_identity`), on resumed TLS sessions, and on both the client and server sides.

The subsections below describe this enforcement in each SSL mode, the checks Vitess runs when it loads a CRL at startup, and how it treats verified chains during a CA rollover.

### Behavior by SSL Mode

In `preferred`, `required`, and `verify_ca` modes, Go's built-in TLS verification is disabled and Vitess builds the certificate chain manually inside the revocation checker — to the configured CA, or to the system roots when no CA is configured — and rejects the connection when that chain cannot be built or verified. A configured CRL rejects each of these connections. Each entry below pairs the rejection with the fix that restores it:

* `required` with a CRL but no CA, against a privately issued server certificate — configure the CA the server's chain leads to.
* A CRL and a root CA, against a server that omits its intermediate certificate — have the server present its whole chain.
* A CRL against a server certificate that has expired or is not valid for server authentication — re-issue the server certificate.

In `verify_identity` mode, Go's own TLS verification stays in effect: it builds and verifies the chain and validates the server's hostname against the certificate, and the CRL check then runs on that already-verified chain.

### Startup Validation

Vitess refuses a CRL at startup when it cannot apply the file as a complete list validated by its issuer. The conditions are:

* a bad signature;
* an issuer CA that lacks the `cRLSign` key usage (the X.509 extension marking a CA authorized to sign CRLs);
* an issuer that is mismatched or differently encoded from the issuer named on the certificates;
* an unsupported signature algorithm;
* a delta, indirect, or scope-limited CRL;
* a file that contains no X.509 CRL block;
* a server CRL configured without a CA;
* a CRL dated more than 5 minutes in the future;
* unsupported critical extensions.

Re-issue the CRL so that its issuer, encoding, authority key identifier, `cRLSign` usage, and signature algorithm are valid and its date is no more than 5 minutes ahead of the current time.

### gRPC Clients

A gRPC client configured with a CRL but with neither a client certificate nor a CA connects with TLS, verifying the server against the system roots.

### Verified Chains and CA Rollover

A peer passes the check when any one verified chain holds no revoked certificate. Within a chain, every certificate except the trust anchor is looked up in the CRLs signed by its issuer, which is the next certificate in the chain. During a CA rollover, a cross-signed intermediate that one root has revoked still passes through the other root. A trust anchor is trusted as configured. Because its own issuer is not part of the peer's chain, Vitess checks it against a CRL only when its issuing certificate is also present in the configured CA file. If that issuer's CRL lists the anchor as revoked, the anchor is rejected for every connection that would end at it — even when the anchor has more than one configured issuer, unlike an interior certificate of a chain, which can still pass through a different, non-revoking issuer.

{{< warning >}}
A configured CRL was not previously enforced by clients in `preferred`, `required`, and `verify_ca` modes, nor on resumed sessions, so connections that succeeded before may now fail closed. Check whether any component is started with a `*-crl` flag before assuming this does not affect you. To keep a formerly working connection alive, configure the CA that the server's chain leads to, have the server present its whole valid chain, or drop the CRL. For a gRPC client, configure the CA alongside the CRL or drop the CRL. Re-issue any CRL that is invalid or dated more than 5 minutes in the future.
{{< /warning >}}
