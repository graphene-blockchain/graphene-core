# graphene-core 1.2.2

**Date:** December 1, 2026
**Branch:** `graphene` ([graphene-blockchain/graphene-core](https://github.com/graphene-blockchain/graphene-core/tree/graphene))
**Tag:** `graphene-1.2.2`
**Previous version:** 1.2.1 — tag `graphene-1.2.1` (October 10, 2026), [release notes](RELEASE_NOTES_1.2.1.md)

## Summary

graphene-core 1.2.2 is a P2P release:

- **IPv6.** The node listens on IPv4 and IPv6 on one port, tells peers all the endpoints it can be reached at, and
  connects to a node that has both over IPv6. New nodes exchange IPv6 addresses and check whether their IPv6 endpoint
  can be reached from outside; old nodes keep talking to them over IPv4.
- **TLS for P2P connections**, on the same port and compatibly with old nodes, for networks whose DPI cuts the plain
  P2P protocol.
- **Reconnecting after an outage of our own network:** the node used to stay isolated for up to hours after losing all
  of its peers at once; now every peer is retried within minutes.
- **Docker:** the examples and `compose.yml` run the node in the host network, which IPv6 needs.

Consensus rules, block format and the chain database are unchanged. New nodes and old nodes work together in one
network; the new P2P messages are ones old nodes skip.

## Changed defaults

An upgrade with the config left as it is changes three things:

- **`0.0.0.0` listens on IPv6 too.** `p2p-endpoint = 0.0.0.0:1776` (also the default of the Docker image) now listens
  on `[::]` and takes IPv4 and IPv6 connections on the same port; on a system without IPv6 it stays on `0.0.0.0`. To
  keep a node IPv4-only, give it a specific IPv4 address or turn off IPv6 on the host. See [Listening](#listening).
- **`p2p-tls = auto`.** The node takes TLS and plain connections on its P2P port and tries TLS first on outbound
  connections, falling back to the plain protocol with an old peer. Without `p2p-tls-cert`/`p2p-tls-key` it makes a
  self-signed certificate at startup. `p2p-tls = off` behaves like an old node. See
  [TLS for P2P connections](#tls-for-p2p-connections).
- **Host network in Docker.** `compose.yml` and the `docker run` examples use the host network
  (`network_mode: host`, `--network host`), so the RPC has to be bound to localhost with `GRAPHENED_RPC_ENDPOINT`.
  A container started the old way (bridge network, published ports) keeps working over IPv4. See
  [README-docker.md](README-docker.md#networking).

## Getting the node

### Docker

```
docker run -d --name graphene --stop-timeout 300 --network host \
    -e GRAPHENED_RPC_ENDPOINT=127.0.0.1:8090 -v graphene-data:/var/lib/graphene \
    grapheneblockchain/graphene-core:1.2.2
```

or the same image from `ghcr.io/graphene-blockchain/graphene-core:1.2.2`. In the host network ports are not published, so
the RPC must be bound to localhost with `GRAPHENED_RPC_ENDPOINT`; the entry point warns when it is not. A node that keeps
the bridge network works over IPv4 only. Other setups, Docker Desktop included, are described in
[README-docker.md](README-docker.md#networking).

### Windows

As in 1.2.1: `graphene-node-win64-1.2.2.zip` from the GitHub release, unpacked into one folder. `witness_node.exe` has
all the P2P changes of this release.

The app is **Graphene Node GUI 1.0.1** (was 1.0.0):
- Seeds and Peers: a **Transport** column (`TLSv1.3` or `plain`); the column "Peer's block" is renamed **Last block**:
  it is the newest block the node knows the peer has, not the peer's head.
- A status bar at the bottom: the app's version, the node's build, peers and how many are under TLS, IPv6.
- The window title has both versions: "Graphene Node GUI 1.0.1 · witness_node 1.2.2-…".
- Zoom: [−] 100% [+] at the right of the status bar, and Ctrl +, Ctrl −, Ctrl 0; the window opens at the last zoom.
- A seed resolves to its IPv6 addresses too: `ipv6seed.graphene.carbon-witness.net` (an AAAA record only) showed
  "name not resolved" although the node was connected to it.
- **Add seed** takes `tls://host:port` and `?sni=name`, as `seed-node` does; it took only `host:port`. Why an address
  is not taken is shown under the field, not at the top of the window.
- The versions moved from the bottom of Settings to the window title and the status bar.
- A peer whose build string has a build tag (below) shows its release as "1.2.2 carbon-build".

The Windows node told its peers `platform: other`: the platform was detected by `_MSC_VER`, and the build is MinGW. It
now says `win32` (with `bitness: 64`), as MSVC builds did.

### From source

See [README.md](README.md#getting-started); the build is unchanged.

## IPv6

### Listening

On a wildcard address (`0.0.0.0`, the default of the Docker image, or `[::]`) the node listens on `[::]`, which takes
IPv4 connections on the same port as well. On a system without IPv6 it falls back to `0.0.0.0`. IPv4 peers are seen at
their IPv4 addresses, not as `::ffff:…`. A specific address, IPv4 or IPv6, is used as given:

```
p2p-endpoint = 0.0.0.0:1776                # IPv4 and IPv6
p2p-endpoint = [2001:db8::1]:1776          # this IPv6 address only
```

`--p2p-endpoint` may be given more than once, e.g. for IPv4 and IPv6 on different ports; each listener has its own
accept loop, and an outbound connection goes out from the listening port of the peer's family.

### Telling peers where to connect

The address field of the P2P hello holds one IPv4 address. A new node also lists the endpoints it accepts connections
on, `listen_endpoints` in the user data of its hello, which old nodes ignore. On a wildcard address these are:

- the public IPv4 endpoint the firewall check found (behind NAT), or the IPv4 address of the host if it is public;
- the global IPv6 address of the host (on Linux and Windows a stable one rather than a temporary privacy address,
  which the system changes daily).

A peer that lists an endpoint at the address we see it connect from counts as reachable and goes into the peer
database. Without this an IPv6 peer, whose hello can only carry `0.0.0.0`, was always taken for firewalled.

`--p2p-advertise` (more than once) replaces the automatic list, e.g. for a node behind NAT or in a Docker network with
a private IPv6 subnet. `--p2p-advertise-v6=false` leaves out the IPv6 endpoints and their check; connections to IPv6
peers still work.

### A node with IPv4 and IPv6

![IPv6 or IPv4: how a connection is made](images/p2p/ipv6-ipv4-choice.svg)

The endpoints a node lists in its hello are kept together in the peer database (`alternate_endpoints`). The connect
loop tries IPv6 records first and skips a record while a connection to another endpoint of the same node is open or
opening. A node with both is connected once, over IPv6; its IPv4 address is tried too when the IPv6 connection is not
up after 3 s (in practice at the next pass of the connect loop, every 10 s). An open IPv4 connection is not dropped to
switch to IPv6.

A rejection "already connected" no longer counts against an address: the node is connected at another one, or from
both sides at once.

### When our IPv6 does not work

IPv6 peers on the internet are not tried while the system has no global IPv6 address (checked every minute; a new
address counts at once), and for 10 minutes after connections to 3 different peers failed over IPv6 in a row while
IPv4 worked. A successful IPv6 connection, ours or a peer's to us, ends the pause. Peers on the loopback or a local
network (`fd00::/8`, `fe80::/10`) need only a route. The node says at start when it has no global IPv6 address, with a
hint about the host network when it runs in Docker.

### Address exchange: `address_v2_message`

Nodes that announce `p2p_ipv6` in their hello answer an address request with `address_v2_message` (type 5018) instead
of `address_message`. It lists the endpoints of each connected node, IPv6 first: the one a connection was made to, and
the other endpoints of its group that worked. A group told by another node only orders the connection attempts; the
hello of the node itself confirms it, so a node cannot keep us from connecting to another one by claiming its address.

Old nodes get `address_message` as before. A peer connected over IPv6 goes there with the IPv4 endpoint it listed, or
not at all: before, an IPv6 endpoint went there as `0.0.0.0:0` and ended up in the peer database of old nodes. Loopback
endpoints go only to a peer that is itself on the loopback.

### Can our IPv6 be reached: `check_firewall_v2`

`check_firewall_v2_message` and its reply (types 5019, 5020) carry an endpoint of either family. A node asks with the
endpoint it wants checked, which must be one it listed in its hello; a helper has another node connect to it, and a
helper without working IPv6 answers "unable to check". The old and the new check share one code path. The old IPv4
check now goes over IPv4 connections only: over IPv6 the helper sees an address the old message cannot carry.

An IPv6 endpoint found unreachable (a router dropping inbound IPv6) is not advertised, with a log line:

```
our IPv6 endpoint [2001:db8::1]:1776 cannot be reached from outside; not advertising it. Allow inbound connections to port 1776 in the router or firewall
```

It is checked again after 30 minutes or when the IPv6 address changes. An inbound IPv6 connection from a public address
marks the endpoint reachable without a check.

### Peer database

IPv6 records go to `p2p/peers_v6.json`, next to `peers.json`. A node of 1.2.1 or older drops the whole `peers.json` on
the first address it cannot parse, so `peers.json` keeps IPv4 records only and stays readable after a downgrade. Both
files are now read record by record: a bad record is skipped alone instead of emptying the database.

### Network info

`network_node_api.get_info` gains `listen_endpoints`, `advertised_endpoints`, `ipv6_usable` and `firewalled_v6`.
`get_connected_peers` shows the `listen_endpoints` a peer gave, and `via_proxy` for a peer that lists only public
endpoints but comes from a private address (e.g. Docker passing IPv6 connections to a bridge network over IPv4).

### Seed nodes

- An IPv6 seed is given in brackets: `[2001:db8::1]:1776`, also `tls://[2001:db8::1]:1776?sni=name`.
- A seed host name resolves to its A and AAAA records. A DNS64 resolver (mobile networks) adds a NAT64 address
  `64:ff9b::a.b.c.d` for every A record: it is not a global IPv6 address of the seed but the way to its IPv4 one
  through the operator's gateway, so where IPv4 works the node connects to the IPv4 address and drops the NAT64 one;
  on an IPv6-only network the NAT64 address is kept. The app's seed list does the same. The peer database does not
  keep NAT64 addresses: on another network they lead nowhere.
- `ipv6seed.graphene.carbon-witness.net` (an AAAA record only) joins the built-in seed list.
- Fixed: the host of a seed was cut at the first colon, so for `[2001:db8::1]:1776` the string `[2001` went into TLS as
  the server name. An IP address, IPv4 or IPv6, is never sent as SNI.

## TLS for P2P connections

Some networks with DPI cut the plain P2P protocol, whose bytes look random from the first one, while they let TLS
through. P2P connections can now run over TLS on the same port:

- TLS goes under the existing stcp encryption, so the stcp layer, the hello signature and all messages stay as they
  are. Certificates are not verified (the hello authenticates the peer); a node without a configured certificate makes
  a self-signed one at startup.
- A server reads the first byte: `0x16` (ClientHello) starts TLS, `0x02`/`0x03` (an stcp key) the plain protocol.
- A client tries TLS; an old server answers with its stcp key, and the client reconnects plainly and remembers the
  address as plain. The hello carries `"p2p_transports": ["tls"]`, so such a peer is connected over TLS again once it
  upgrades.

![TLS or plain: how a connection is made](images/p2p/tls-choice.svg)

```
p2p-tls = auto            # default; always: TLS only; off: like an old node
p2p-tls-cert = cert.pem   # optional, with p2p-tls-key
seed-node = tls://seed.example.org:1776
seed-node = tls://1.2.3.4:1776?sni=example.org
```

`get_connected_peers` shows `"transport": "plain"` or the TLS version.

## Reconnecting after a network outage

- **Retry from an OS-selected port.** The node binds its outbound connections to its listening port. While an earlier
  connection between the same two endpoints is still in TIME_WAIT or FIN_WAIT, `connect()` fails with "Cannot assign
  requested address" (EADDRNOTAVAIL). After losing all of its peers at once the node could reconnect to none of them.
  A connection that fails before the TCP connect is now retried once from a port the OS picks. A connect that the node
  aborted itself (the peer gave no answer within the handshake timeout) is not retried: such a retried connection
  belonged to no peer and stayed open (seen on Windows: one more socket every 30 seconds for each unresponsive peer).
- **The retry delay is capped.** It was (failed attempts + 1) × 30 s, and the count was never reset, so a peer that
  had failed a few hundred times over weeks was retried every one to two and a half hours. The count is reset after a
  successful handshake, and the multiplier is capped at 11: every peer is retried at least every 5.5 minutes.
- The peer database record of a connection we opened is the address we connected to, so the reset of failed attempts,
  the TLS support learned from a hello and connection errors reach the record the connect loop retries.

## Docker

`compose.yml` and the `docker run` examples use the host network (`network_mode: host`, `--network host`) with
`GRAPHENED_RPC_ENDPOINT=127.0.0.1:8090`. In a bridge network without IPv6, Docker passes inbound IPv6 connections to the
container over IPv4 through its proxy, and the peers show up as `172.17.0.1`. The entry point warns when the container
runs in the host network with the RPC on a wildcard address. [README-docker.md](README-docker.md#networking) describes
the host network, the bridge network with and without IPv6, and Docker Desktop.

## Other fixes

- **Witness:** the minority fork message printed a participation of 28.12% as "2812%".
- **Firewall check:** a request to check `0.0.0.0` (what an IPv6 endpoint becomes in the old message) is answered
  "unable to check"; a connection to `0.0.0.0` reaches the helper itself on Linux. The answer "unable to check" was built
  but never sent. A successful check put the endpoint of the helper, not of the checked node, into the peer database.
- An inbound endpoint `0.0.0.0` from a hello is not taken as the address of the peer.
- **A second address of a connected node:** a node reachable at two ports (HK publishes its P2P port and an old one)
  lists only one of them in its hello. The node connected to the other one every 30 seconds and rejected it as a
  second connection to the same node. Such an address is now noted as an alternate endpoint of that node and is not
  retried while the connection lasts.
- **Sync from a distant peer:** a peer that did not answer `fetch_blockchain_item_ids` within 1 second was
  disconnected, so during sync over a long route (RTT ~250 ms) the only good peer was dropped and reconnected every
  10–30 seconds. The answer now has 5 seconds (`GRAPHENE_NET_SYNC_ITEM_IDS_TIMEOUT`); blocks and transactions keep 1 second.

## CI

- The tests workflow builds and runs `app_test`, `cli_test` and fc's `any_ip_test` on pushes to work branches and on
  pull requests; `chain_test` runs on manual starts and for release tags. The docker and windows workflows build only
  the binaries.
- **Build tag.** The CMake option `GRAPHENE_BUILD_TAG` puts who built the node into its build string, between the
  version and the commit: `1.2.2-carbon-1a2b3c4d`, also in the user agent peers see. The docker and windows workflows
  set it to `carbon` in carbon-witness/graphene-core only; other builds keep `1.2.2-<commit>`.
- A push to a `release/` branch publishes the image to ghcr.io as `release-X.Y.Z` and `sha-<commit>`, to try it on test
  nodes before the tag. Docker Hub, `latest` and the GitHub release stay with the tags.

## Testing

- `app_test`: P2P over `[::1]` with TLS; a node on `[::]` with an IPv4 and an IPv6 client; two listeners; the advertise
  options as a peer sees them; address exchange over `address_v2_message`; the IPv6 records in `peers_v6.json`; seed
  addresses with IPv6; TLS between new and old nodes; the reconnect test over IPv4 and, on a machine with a global IPv6
  address, over IPv6.
- fc `any_ip_test`: IPv4/IPv6 addresses and endpoints, their strings and serialization, dual-stack and IPv6-only
  sockets on the loopback, resolving.
- A test network of six nodes on its own genesis, in four networks: IPv4 and IPv6 nodes in Moscow (two providers) and
  Germany, an IPv4-only node in Hong Kong and a node of 1.2.1. Checked: connections over IPv6 with TLS between new
  nodes and no second connection over IPv4; IPv4 with TLS between the IPv4-only node and the others; plain connections
  between 1.2.1 and 1.2.2; `address_v2_message`; `check_firewall_v2` across networks, with the port open and blocked;
  no IPv6 attempts from the IPv4-only node.
- The witness node `carbon-witness` ran the release branch on mainnet before the tag.

## Compatibility

- No protocol changes in consensus, no hardforks; the chain database format is unchanged.
- **P2P with old nodes:** the new message types 5018–5020 are in the range old nodes skip when unknown, and are sent
  only to peers that announced `p2p_ipv6`. New keys in the user data of the hello (`p2p_ipv6`, `listen_endpoints`,
  `p2p_transports`) are ignored by old nodes. TLS falls back to the plain protocol with an old peer.
- **Peer database:** new fields of the records (`transport`, `tls_server_name`, `alternate_endpoints`,
  `alternate_endpoints_confirmed`) are ignored by old nodes; IPv6 records are in `peers_v6.json`. A downgrade keeps
  `peers.json` readable.
- **Options:** `p2p-endpoint`, `seed-node` and `p2p-advertise` take IPv6 endpoints in brackets; `p2p-endpoint` may be
  repeated.
- **Docker:** the documented setup moves to the host network. A container started the old way (bridge network,
  published ports) keeps working over IPv4.
- **Listening on `0.0.0.0` now also takes IPv6** where the system has it. To keep a node IPv4-only, give it a specific
  IPv4 address or turn off IPv6 on the host.

## Known limitations

- **No switch of an open connection.** A node connected to a peer over IPv4 (e.g. because the IPv6 address was in its
  retry pause at the time) stays on IPv4 until the next reconnect.
- **Firewall checks run on outbound connections** and need a helper that is not connected to the checked node. In a
  small network where every node is connected to every other the result can stay "unknown"; an inbound IPv6 connection
  from the internet settles it.
- **Mainnet has no other IPv6 nodes yet.** IPv6 helps once more nodes run 1.2.2: until then the node talks to the
  network over IPv4, as before.
- `get_current_connections_reply` (a diagnostic message) still carries IPv6 peers as `0.0.0.0`.
- **A restart right after a network failure can wait for the port.** Before listening the node checks that no other
  program holds its P2P port, with a socket without `SO_REUSEADDR`; its outbound connections go out from the same
  port. When the node stopped while its network was down, the closing connections stay for up to about two minutes,
  and the new process waits for them (`Still waiting for port …`), with neither P2P nor RPC meanwhile. A normal
  restart does not wait. As in earlier releases.

## Components

| Repository | Branch | Commit |
|---|---|---|
| [graphene-blockchain/graphene-core](https://github.com/graphene-blockchain/graphene-core/tree/graphene) | `graphene` | `graphene-1.2.2` |
| [graphene-blockchain/graphene-fc](https://github.com/graphene-blockchain/graphene-fc/tree/graphene) | `graphene` | `16d3422` |
| [graphene-blockchain/websocketpp](https://github.com/graphene-blockchain/websocketpp/tree/fc) | `fc` | `571a7b0` |
| [graphene-blockchain/editline](https://github.com/graphene-blockchain/editline/tree/graphene) | `graphene` | `224e256` |
| [graphene-blockchain/secp256k1-zkp](https://github.com/graphene-blockchain/secp256k1-zkp/tree/graphene) | `graphene` | `bd06794` |

websocketpp, editline and secp256k1-zkp are unchanged since 1.2.0.

## Commits

The tag `graphene-1.2.2` is on the merge commit of the documentation PR; the lists below are the commits of each PR.
The commit that last updated these lists is not in them.

**graphene-fc** ([#5](https://github.com/graphene-blockchain/graphene-fc/pull/5))
- [`cd0e88e`](https://github.com/graphene-blockchain/graphene-fc/commit/cd0e88e) ip: addresses and endpoints of either family, IPv4 or IPv6
- [`87ea523`](https://github.com/graphene-blockchain/graphene-fc/commit/87ea523) tcp: sockets, listening and resolving for IPv6
- [`b850c42`](https://github.com/graphene-blockchain/graphene-fc/commit/b850c42) network: the local address the system would use towards a host
- [`96791c6`](https://github.com/graphene-blockchain/graphene-fc/commit/96791c6) network: a stable IPv6 address instead of a temporary one on Windows too

**graphene-core: P2P and node** ([#14](https://github.com/graphene-blockchain/graphene-core/pull/14))
- [`9562fc3b`](https://github.com/graphene-blockchain/graphene-core/commit/9562fc3b) net: retry an outbound connection from an OS-selected port
- [`50616511`](https://github.com/graphene-blockchain/graphene-core/commit/50616511) net: reset a peer's failed attempts on success and cap the retry delay
- [`3363cbee`](https://github.com/graphene-blockchain/graphene-core/commit/3363cbee) witness: participation percent in the minority fork message
- [`6501c51e`](https://github.com/graphene-blockchain/graphene-core/commit/6501c51e) tests: keep the options of the reconnect test's nodes alive
- [`20bfef0c`](https://github.com/graphene-blockchain/graphene-core/commit/20bfef0c) tests: reconnect test with an earlier connection that is not closed
- [`9383d14e`](https://github.com/graphene-blockchain/graphene-core/commit/9383d14e) net: the outbound connect retry comment names the actual cause
- [`f81238b5`](https://github.com/graphene-blockchain/graphene-core/commit/f81238b5) net: TLS for P2P connections on the same port
- [`5851aa38`](https://github.com/graphene-blockchain/graphene-core/commit/5851aa38) tests: P2P TLS between new and old nodes, seed node addresses
- [`8a698c1f`](https://github.com/graphene-blockchain/graphene-core/commit/8a698c1f) fc: addresses, sockets and resolving for IPv6
- [`41c1aa02`](https://github.com/graphene-blockchain/graphene-core/commit/41c1aa02) net: carry addresses as any_endpoint, IPv4 behaviour unchanged
- [`934dcf86`](https://github.com/graphene-blockchain/graphene-core/commit/934dcf86) p2p: seed nodes and peer records for IPv6 in the 1.2.2 changes
- [`d61b5d64`](https://github.com/graphene-blockchain/graphene-core/commit/d61b5d64) p2p: listen on IPv6, tell peers the endpoints to connect to
- [`71269824`](https://github.com/graphene-blockchain/graphene-core/commit/71269824) p2p: prefer IPv6 for a node with both, stop trying IPv6 when it does not work
- [`3aa90b59`](https://github.com/graphene-blockchain/graphene-core/commit/3aa90b59) p2p: address_v2 and check_firewall_v2 for IPv6 endpoints
- [`9227ac2a`](https://github.com/graphene-blockchain/graphene-core/commit/9227ac2a) p2p: options for listening and advertising, IPv6 in network info
- [`60bfc635`](https://github.com/graphene-blockchain/graphene-core/commit/60bfc635) p2p: IPv6 peers on a local network or the loopback without a global address
- [`dfe5d4bc`](https://github.com/graphene-blockchain/graphene-core/commit/dfe5d4bc) p2p: cancel the accept loops before closing their servers
- [`9966d5ce`](https://github.com/graphene-blockchain/graphene-core/commit/9966d5ce) p2p: the IPv4 firewall check only over an IPv4 connection
- [`386ba475`](https://github.com/graphene-blockchain/graphene-core/commit/386ba475) p2p: no 0.0.0.0:0 for old nodes in address_message
- [`9e93e1d5`](https://github.com/graphene-blockchain/graphene-core/commit/9e93e1d5) p2p: no loopback endpoints in the addresses for a peer elsewhere
- [`c6c7b155`](https://github.com/graphene-blockchain/graphene-core/commit/c6c7b155) p2p: an inbound IPv6 connection from the internet shows our endpoint can be reached
- [`8d6a3af4`](https://github.com/graphene-blockchain/graphene-core/commit/8d6a3af4) Version 1.2.2
- [`76eeeeb2`](https://github.com/graphene-blockchain/graphene-core/commit/76eeeeb2) p2p: 5 seconds for a peer to answer the request for sync item ids
- [`e56e6755`](https://github.com/graphene-blockchain/graphene-core/commit/e56e6755) p2p: no retry of a connect the node aborted itself
- [`6d751ebd`](https://github.com/graphene-blockchain/graphene-core/commit/6d751ebd) p2p: a Windows node tells its peers platform win32, not other
- [`9d2c0d00`](https://github.com/graphene-blockchain/graphene-core/commit/9d2c0d00) fc: a stable IPv6 address instead of a temporary one on Windows too; gui: zoom, IPv6 seeds
- [`73d289fc`](https://github.com/graphene-blockchain/graphene-core/commit/73d289fc) p2p: no NAT64 addresses where IPv4 works
- [`7e040836`](https://github.com/graphene-blockchain/graphene-core/commit/7e040836) p2p: a second address of a connected node is not retried every 30 seconds
- [`7a8d8c22`](https://github.com/graphene-blockchain/graphene-core/commit/7a8d8c22) build: a build tag in the build string, carbon for builds of carbon-witness/graphene-core

**graphene-core: Docker, Windows build, app and CI** ([#15](https://github.com/graphene-blockchain/graphene-core/pull/15))
- [`aa82154b`](https://github.com/graphene-blockchain/graphene-core/commit/aa82154b) ci: build and run app_test and cli_test
- [`5d416b60`](https://github.com/graphene-blockchain/graphene-core/commit/5d416b60) tests: reconnect test with an earlier connection that is not closed
- [`58f2d0aa`](https://github.com/graphene-blockchain/graphene-core/commit/58f2d0aa) docker: run the node in the host network by default
- [`3482070d`](https://github.com/graphene-blockchain/graphene-core/commit/3482070d) fc: addresses, sockets and resolving for IPv6
- [`12ad7e8b`](https://github.com/graphene-blockchain/graphene-core/commit/12ad7e8b) ci: push the image of a release branch to ghcr.io for test nodes
- [`abffebdf`](https://github.com/graphene-blockchain/graphene-core/commit/abffebdf) gui 1.0.1: Transport column, status bar, versions in the window title
- [`ea5c97be`](https://github.com/graphene-blockchain/graphene-core/commit/ea5c97be) gui: the status bar starts with the app's version, without the P2P port
- [`43f5ba99`](https://github.com/graphene-blockchain/graphene-core/commit/43f5ba99) fc: a stable IPv6 address instead of a temporary one on Windows too; gui: zoom, IPv6 seeds
- [`776214ff`](https://github.com/graphene-blockchain/graphene-core/commit/776214ff) gui: Add seed takes tls://host:port and ?sni=name, as the node does
- [`af7de385`](https://github.com/graphene-blockchain/graphene-core/commit/af7de385) gui: the Add seed error under the field, no versions under Settings, zoom as [-] 100% [+]
- [`0189c9af`](https://github.com/graphene-blockchain/graphene-core/commit/0189c9af) p2p: no NAT64 addresses where IPv4 works
- [`2c816bcd`](https://github.com/graphene-blockchain/graphene-core/commit/2c816bcd) build: a build tag in the build string, carbon for builds of carbon-witness/graphene-core

**graphene-core: documentation** ([#16](https://github.com/graphene-blockchain/graphene-core/pull/16))
- [`7ebad4d8`](https://github.com/graphene-blockchain/graphene-core/commit/7ebad4d8) docker: run the node in the host network by default
- [`16fe3673`](https://github.com/graphene-blockchain/graphene-core/commit/16fe3673) p2p: listen on IPv6, tell peers the endpoints to connect to
- [`c297f4c3`](https://github.com/graphene-blockchain/graphene-core/commit/c297f4c3) docs: release notes for 1.2.2 (draft)
- [`a0fb2f27`](https://github.com/graphene-blockchain/graphene-core/commit/a0fb2f27) docs: README for 1.2.2, with a section on the P2P network
- [`4c69d6ce`](https://github.com/graphene-blockchain/graphene-core/commit/4c69d6ce) docs: the release notes list the README commit
- [`3de0c633`](https://github.com/graphene-blockchain/graphene-core/commit/3de0c633) p2p: 5 seconds for a peer to answer the request for sync item ids
- [`b86c9f02`](https://github.com/graphene-blockchain/graphene-core/commit/b86c9f02) p2p: no retry of a connect the node aborted itself
- [`9a3b1df1`](https://github.com/graphene-blockchain/graphene-core/commit/9a3b1df1) gui 1.0.1: Transport column, status bar, versions in the window title
- [`5a937bdb`](https://github.com/graphene-blockchain/graphene-core/commit/5a937bdb) gui: the status bar starts with the app's version, without the P2P port
- [`6c976a2b`](https://github.com/graphene-blockchain/graphene-core/commit/6c976a2b) fc: a stable IPv6 address instead of a temporary one on Windows too; gui: zoom, IPv6 seeds
- [`c81d0131`](https://github.com/graphene-blockchain/graphene-core/commit/c81d0131) gui: Add seed takes tls://host:port and ?sni=name, as the node does
- [`e1ba5c0b`](https://github.com/graphene-blockchain/graphene-core/commit/e1ba5c0b) gui: the Add seed error under the field, no versions under Settings, zoom as [-] 100% [+]
- [`7e11c414`](https://github.com/graphene-blockchain/graphene-core/commit/7e11c414) p2p: no NAT64 addresses where IPv4 works
- [`657df4eb`](https://github.com/graphene-blockchain/graphene-core/commit/657df4eb) p2p: a second address of a connected node is not retried every 30 seconds
- [`d1271ef1`](https://github.com/graphene-blockchain/graphene-core/commit/d1271ef1) docs: a restart right after a network failure can wait for the P2P port, in the known limitations
- [`434495ef`](https://github.com/graphene-blockchain/graphene-core/commit/434495ef) docs: the release notes list the commits of November 27-28 and fc 5e1db8a
- [`85128da4`](https://github.com/graphene-blockchain/graphene-core/commit/85128da4) docs: diagrams of how a connection picks IPv6 or IPv4 and TLS or plain, in the 1.2.2 notes
- [`78b3c6de`](https://github.com/graphene-blockchain/graphene-core/commit/78b3c6de) docs: the release notes list the commits since the last list update
- [`d4362257`](https://github.com/graphene-blockchain/graphene-core/commit/d4362257) build: a build tag in the build string, carbon for builds of carbon-witness/graphene-core
- [`f308ee96`](https://github.com/graphene-blockchain/graphene-core/commit/f308ee96) docs: the release notes list the build tag commit
- [`636d5d57`](https://github.com/graphene-blockchain/graphene-core/commit/636d5d57) docs: the 1.2.2 release notes dated November 29, 2026, on the graphene branch
