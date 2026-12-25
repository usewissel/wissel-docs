---
title: 0022. A plugin's connections go through the host's gate
status: accepted
updated: 2026-12-25
---

# 0022. A plugin's connections go through the host's gate

## Context

A plugin reaches only the sites it declared, and a name reaches only public addresses: the local network and the user's own computer only through an address or `localhost` the plugin declared ([plugin-contract.md](../10-architecture/plugin-contract.md#sites)). A check on the name alone does not hold that. Whoever controls a name a plugin may reach can point it at the local network, as DNS rebinding does, and a plugin with `*` can be handed any name. The host has to check the address a name resolved to, and the connection has to go to that very address.

`net.request` resolves names inside Chromium, after the host has looked ([ADR-0020](0020-a-plugins-requests-and-downloads-go-through-net-request.md)). A throwaway experiment on Electron 45.8.2 on macOS, kept nowhere, tried what the host can do about it; what it showed is below.

## Decision

Every connection of a plugin's session goes through a gate of its own in the main process: a SOCKS5 proxy on 127.0.0.1, set as the session's proxy with loopback not exempt. The gate checks the host against the plugin's sites before resolving it, resolves it with the session's own `resolveHost`, keeps the addresses the sites let it reach and connects to those alone, and refuses the connection when none is left.

## Alternatives considered

- **Resolve with `ses.resolveHost` before each request and each redirect, then let `net.request` connect.** It catches a name pointed at the local network in the ordinary case, and a name with a public and a local address at once. It leaves a race: `net.request` resolves the name again, and Chromium's own resolver, the default on macOS, keeps a record only as long as its TTL says, so a name with a TTL of 0 that answers otherwise the second time sends the request to the local network and gets its answer back. It also costs a lookup at every redirect.
- **Cancel in the session's filter, once the response's headers tell the address.** Electron's types give `details.ip` to `onBeforeRedirect` alone, but at run time it is also in `onHeadersReceived`, the last listener that can cancel. By then the request, with its method, headers and body, has reached the device: cancelling keeps a plugin from reading a router's or a printer's answer, not from sending it a request. Together with the first, it leaves that blind request in the race.
- **The gate in a `utilityProcess`.** The same gate, off the main process's event loop. Kept in reserve, to take up if the downloads of the queue show the main process busy: on loopback, 4 GiB came through the gate in the main process at about 1.8 GiB/s, against 4.8 GiB/s without it, with the event loop no later than when idle, and the internet is far slower than that.

## Consequences

- Resolution and connection are one step in one place, which Chromium never takes itself for a plugin's session, so no race is left: a name that resolves elsewhere a moment later cannot take a connection there. Whatever the session connects for, a plugin's requests now, browser views and sign-in windows later, keeps to the plugin's sites at the level of connections.
- The gate rests on behaviour of Chromium that Electron does not promise. All of it was observed on Electron 45.8.2, and all of it is to be tried again with every update of Electron:
  - Chromium hands a SOCKS5 proxy the host's name, an IP address as text, and resolves no name itself: its net log showed no lookup of a request's host but those the network quality estimator makes in the cache alone.
  - `<-loopback>` among the proxy's bypass rules sends `localhost`, `127.0.0.1`, `[::1]` and the names under `localhost` through the gate too.
  - With the gate not listening, a request fails with `net::ERR_PROXY_CONNECTION_FAILED` instead of going direct, and nothing reaches the site. After a refusal Chromium marks the proxy bad, and keeps using it, since it has no other.
  - QUIC does not go past it: for sites that offer HTTP/3, a session without the gate opened QUIC sessions, and one behind it opened none, every request a TCP tunnel through the gate.
- `net.request` reports every refusal of the gate the same way, `net::ERR_SOCKS_CONNECTION_FAILED`, so the gate notes for a request that watches a host and port why it refused, and the request tells the plugin from that.
- The session's filter stays as a second line ([ADR-0020](0020-a-plugins-requests-and-downloads-go-through-net-request.md)): it checks the names of requests, the gate those of connections and the addresses they lead to.
- All of a plugin's traffic passes through the main process.
- The user's system proxy is not used. A plugin's request goes direct, past it, so a site the user reaches only through the proxy, one blocked where they are, does not open, and the site sees the user's own address. A VPN that takes all of the computer's traffic is not touched. How the gate is to reach a site through the system's proxy, with `ses.resolveProxy` for its address and a connection through the proxy it names, is open.
- A VPN client in fake-ip mode answers every name with an address in `198.18.0.0/15` and connects on to the name itself, so where it takes a name is out of the host's sight. Those addresses count as public, or every request under such a client would be refused.
