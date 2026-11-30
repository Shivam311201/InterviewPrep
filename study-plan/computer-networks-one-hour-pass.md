# Computer networks — 1-hour interview pass

**Sequence:** complete the four-hour DBMS, one-hour Azure AI Search, and
two-hour OSTEP persistence passes first.

**Goal:** build one coherent mental model from application request to packets,
transport, secure HTTP, server routing, and response. This is compressed
interview coverage, not proof of implementation skill or retained mastery.

**Total focused study:** exactly 60 minutes.

## Block 1 — Layers, encapsulation, and local delivery

**Time:** 00:00–00:10 (10 minutes)

- Client/server model, sockets, IP addresses, and ports.
- Application, transport, network, link, and physical responsibilities.
- Encapsulation: HTTP data, transport segment/datagram, IP packet, link frame.
- MAC addressing, Ethernet/Wi-Fi framing, switches, and ARP/neighbor discovery.
- Same-subnet delivery versus sending to a default gateway.

**Checkpoint:** trace a payload down the sender's stack and up the receiver's
stack without mixing link, IP, port, and application responsibilities.

## Block 2 — IP addressing, subnets, routing, and NAT

**Time:** 00:10–00:20 (10 minutes)

- IPv4 and IPv6 purpose.
- CIDR prefix, network and host portions, and basic subnet calculation.
- Router forwarding tables, longest-prefix match, hops, and TTL/hop limit.
- Private versus public addresses.
- NAT/PAT connection mappings and their trade-offs.
- DHCP purpose and default network configuration.

**Checkpoint:** decide whether two addresses share a subnet, identify the next
hop, and explain how multiple private clients share one public IPv4 address.

## Block 3 — DNS resolution

**Time:** 00:20–00:30 (10 minutes)

- Stub resolver, recursive resolver, root, TLD, and authoritative servers.
- A/AAAA, CNAME, MX, and NS record purposes.
- Recursive and iterative resolution.
- Caches, TTL, negative caching, and propagation behavior.
- UDP for common queries, TCP when needed, and encrypted DNS at a high level.

**Checkpoint:** trace an uncached hostname lookup and explain why changing a DNS
record does not instantly update every client.

## Block 4 — UDP and reliable TCP

**Time:** 00:30–00:40 (10 minutes)

- UDP datagrams, low overhead, and application-owned reliability.
- TCP connections, byte streams, and the three-way handshake.
- Sequence and acknowledgement numbers, retransmission, and duplicate handling.
- Sliding windows and flow control.
- Congestion control purpose.
- Connection teardown, `TIME_WAIT`, timeouts, and resets.

**Checkpoint:** compare TCP and UDP for one API call, live media stream, DNS
query, and reliable file transfer; trace one lost TCP segment.

## Block 5 — HTTP and TLS

**Time:** 00:40–00:50 (10 minutes)

- HTTP methods, status codes, headers, body, idempotency, and caching.
- Persistent connections and connection pooling.
- HTTP/1.1 request ordering, HTTP/2 multiplexing, and HTTP/3 over QUIC.
- TLS handshake purpose, certificates, hostname validation, trust chains, and
  session resumption.
- Encryption, integrity, and authentication as separate guarantees.

**Checkpoint:** explain why HTTPS still uses HTTP semantics and what TLS proves
before application data is accepted.

## Block 6 — End-to-end request and production boundaries

**Time:** 00:50–01:00 (10 minutes)

Trace typing an HTTPS URL through:

1. Browser parsing and cache checks.
2. DNS resolution.
3. Route, ARP/neighbor discovery, and NAT.
4. TCP plus TLS, or QUIC for HTTP/3.
5. Proxy/CDN/load balancer.
6. Application server and downstream service.
7. HTTP response and browser processing.

Then distinguish forward proxy, reverse proxy, load balancer, firewall, CDN,
and gateway. Locate failures using DNS lookup, connection, TLS, HTTP status,
latency, packet-loss, and server evidence.

**Final output:** draw one sequence diagram for the complete secure request and
label every address, port, protocol, connection, cache, timeout, and trust
boundary.

Record imprecise explanations as follow-up gaps. This hour does not complete the
roadmap's later networking implementation, assessment, or delayed-recall work.
