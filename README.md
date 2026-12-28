# Secure Internet Edge: a dual-provider BGP lab

A lab project. I built it in GitHub Codespaces with Containerlab and FRRouting to practise BGP design and routing security. It is not production or client work.

## Scenario

Harbourlane Hosting is an invented small hosting company. It owns one public network, `198.51.100.0/24`, and connects to the internet through two providers:

- **isp-a**: the main provider
- **isp-b**: the backup provider

A second customer of isp-b, called **attacker**, tries to steal Harbourlane's traffic.

The goals were:

1. Use isp-a for traffic in both directions, and fall back to isp-b only if isp-a fails.
2. Stop a prefix hijack and a route leak.
3. Protect the BGP sessions themselves.

## Topology

![Network diagram](diagrams/topology.png)

| Router | Role | AS | Router ID |
|---|---|---|---|
| edge-a | Harbourlane, main exit | 64500 | 10.255.0.1 |
| edge-b | Harbourlane, backup exit | 64500 | 10.255.0.2 |
| isp-a | Main provider | 64501 | 10.255.0.11 |
| isp-b | Backup provider | 64502 | 10.255.0.12 |
| attacker | Another customer of isp-b | 64510 | 10.255.0.66 |

All AS numbers are from the private range. All addresses are documentation or test ranges, not real public addresses.

## IP plan

| Cable | Link | Network | Addresses |
|---|---|---|---|
| 1 | edge-a to isp-a | 192.0.2.0/30 | edge-a eth1 .1, isp-a eth1 .2 |
| 2 | edge-b to isp-b | 192.0.2.4/30 | edge-b eth1 .5, isp-b eth1 .6 |
| 3 | isp-a to isp-b | 192.0.2.8/30 | isp-a eth2 .9, isp-b eth2 .10 |
| 4 | attacker to isp-b | 192.0.2.12/30 | attacker eth1 .13, isp-b eth3 .14 |
| 5 | edge-a to edge-b | 10.40.1.0/30 | edge-a eth2 .1, edge-b eth2 .2 |

Other prefixes used in tests:

- `198.51.100.0/24`: Harbourlane's network
- `198.18.1.0/24`: a network behind isp-a, used for the route leak test
- `203.0.113.0/24`: split into four /26s for the max-prefix test

## Technologies

- Containerlab 0.83.0 and FRRouting 10.7.1 (`quay.io/frrouting/frr:containerlab-10.7.1`), running in GitHub Codespaces
- eBGP and iBGP
- Prefix lists and route maps
- AS-path prepending and local preference
- Default routes from the providers (`default-originate`), and `next-hop-self` on iBGP
- Customer prefix filtering and maximum-prefix
- TCP MD5 session passwords and GTSM (`ttl-security hops 1`)

## Design decisions

| Decision | Why |
|---|---|
| Main and backup providers, not load sharing | The company needs a backup, and a clear main path is easier to predict and troubleshoot. |
| Local preference 200 on routes from isp-a (edge-a) | Makes both edge routers send outgoing traffic through isp-a. iBGP shares the value with edge-b. |
| AS-path prepending (64500 twice) towards isp-b (edge-b) | Makes the backup path longer, so incoming traffic uses isp-a. One extra AS would only have tied with the main path. |
| `next-hop-self` on the iBGP session | edge-b saw the main default route with next hop 192.0.2.2, an address on a cable it isn't connected to. With `next-hop-self`, the next hop is edge-a. |
| Edges accept only `0.0.0.0/0` from the providers | Harbourlane only needs a default route, so nothing else is trusted. |
| Edges announce only `198.51.100.0/24` | Stops Harbourlane leaking provider routes. |
| Providers accept only what each customer owns | Stops hijacks and leaks, even when a customer makes a mistake. |
| Static route to Null0 for each announced network | Gives BGP a route to announce. |

## Verification

| Check | Result |
|---|---|
| Ping on all five cables | 0% packet loss on each |
| Before BGP, edge-a pings the attacker | `Network unreachable` |
| eBGP and iBGP sessions | All up |
| isp-b's path to 198.51.100.0/24 before prepending | Chose the backup, `64500` via edge-b |
| After prepending | Chose the main, `64501 64500` via isp-a |
| edge-b's default route after local preference | Via edge-a, LocPrf 200 |
| Edges' BGP tables after filtering | Only `0.0.0.0/0` and Harbourlane's own network |

## Failure and attack tests

### 1. Main link failure (cable 1)

I shut edge-a's port on cable 1. isp-b moved to the backup path, `64500 64500 64500` via edge-b. After `no shutdown`, it went back to `64501 64500` via isp-a by itself.

This shows the **routes** failing over. I did not test traffic from end hosts.

### 2. Prefix hijack

The attacker announced `198.51.100.0/24` while isp-b accepted everything.

- **Before:** isp-b chose the attacker's path, `64510`, because it was shortest. isp-a was not fooled, because its direct path from edge-a, `64500`, was shorter than `64502 64510`.
- **Fix:** a customer prefix filter on isp-b. The attacker may only announce its own link, 192.0.2.12/30.
- **After:** the `64510` path disappeared from isp-b, and from isp-a too.

### 3. Route leak

isp-a announced `198.18.1.0/24`.

- **Before:** edge-b knew this route but did not advertise it to any peer, because its outbound filter only allows Harbourlane's network.
- **Leak:** I added a careless `permit` rule to edge-b's outbound route map. isp-b then had a second path, `64500 64501`, through Harbourlane.
- **Why it matters:** when I shut cable 3 (isp-a to isp-b), isp-b used that path. Traffic for isp-a's network would have gone through Harbourlane's small network.
- **Fix 1, provider:** a customer filter on isp-b blocked the leak while edge-b's mistake was still active. Harbourlane's own routes still arrived.
- **Fix 2, customer:** I removed the bad rule. edge-b showed `Not advertised to any peer` again.

### 4. Maximum prefix

- **Normal max-prefix works.** The customer was allowed `203.0.113.0/24` in pieces up to /26. When it sent four /26s against a limit of 3, isp-b closed the session with `Idle (PfxCt)`. After the customer removed the routes and I reset the session, it came back up.
- **`force` did not work as I expected.** See problems below.

### 5. Session protection

| Test | One side configured | Both sides configured |
|---|---|---|
| TCP MD5 password | Session stuck in `Connect` | Session up, routes received |
| GTSM (`ttl-security hops 1`) | Session stuck in `OpenSent` | Session up, after clearing both sides |

Both protections are on cables 1 and 2.

## Problems I hit

- **Duplicate IP address.** I first gave isp-a the wrong address, then the right one. FRR added the second address instead of replacing the first, so both routers had 192.0.2.1 and the ping failed with 100% loss. I removed it with `no ip address`.
- **Lab would not start after the codespace paused.** `deploy` failed with "cannot be reconciled". The fix was `containerlab destroy`, then `deploy`, without `--cleanup`, so the saved configs were kept.
- **`maximum-prefix ... force` did not trigger.** With `soft-reconfiguration inbound`, isp-b received 5 routes, filtered all 5 and showed `0 accepted`. The session stayed up, even after a hard reset. The FRR documentation says `force` should count filtered routes. I don't know why it didn't in my test, so I tested the normal max-prefix instead.
- **GTSM stayed in `OpenSent`.** After both sides had the setting, the session stayed stuck until I cleared it on both routers.
- **Wrong neighbour address.** I once used edge-b's own address as its neighbour, and FRR replied `Unknown neighbor`.
- **Publishing safely.** My first commit used my personal email, so I switched to GitHub's noreply address and rewrote the history. Session passwords are replaced with `REDACTED` before the configs are uploaded.

## Limitations

- These are FRRouting containers, not Cisco or Juniper routers.
- Failover was tested at the routing level, not with end-host traffic.
- **RPKI was not built.** The RPKI module file exists in the image, but it isn't loaded, and the lab has no validator.
- **Control plane policing was not built.** FRR has no CoPP feature, and the router containers have no iptables or nftables.
- The link between the two providers still accepts all routes. Real providers filter it with data from external databases.
- IPv6 is not covered.
- The files in `configs/` are not loaded automatically, and rebuilding the lab from them has not been tested yet. Passwords in them show as `REDACTED`.

## Lessons learned

- BGP chooses the shortest AS path by default, not the path you want. Local preference controls outgoing traffic, and prepending influences incoming traffic.
- A hijack can fool only part of the internet, which makes it harder to notice.
- Filtering on both sides, customer and provider, stopped a leak even when one side made a mistake.
- Check that a feature works, instead of trusting the documentation.
- Check for secrets before publishing.

## Repository layout

```
configs/      final router configs (passwords redacted)
diagrams/     network diagram
screenshots/  evidence for each test, numbered in order
edge-lab.clab.yml   Containerlab topology
```

## How to run

1. Open this repository in GitHub Codespaces.
2. Install Containerlab:

   ```bash
   bash -c "$(curl -sL https://get.containerlab.dev)"
   ```

3. Start the lab:

   ```bash
   sudo containerlab deploy -t edge-lab.clab.yml
   ```

4. Open a router:

   ```bash
   docker exec -it clab-edge-lab-edge-a vtysh
   ```

5. After the codespace pauses, restart with `sudo containerlab destroy -t edge-lab.clab.yml`, then deploy again.
