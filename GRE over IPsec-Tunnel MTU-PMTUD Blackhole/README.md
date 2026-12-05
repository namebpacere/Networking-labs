# GRE over IPsec: Tunnel MTU & the PMTUD Blackhole

The architecture builds on the previous one.

<img width="385" height="278" alt="image" src="https://github.com/user-attachments/assets/dd986253-9f25-4714-bd9a-63ca492ff653" />


*R1 and R4 are now interconnected through a new WAN router R5; the tunnel runs over the WAN, BGP on the R2 side unchanged and note that the direct link between R1 and R4 has been removed. Howevere configs were kept*

**R5:** WAN transit router: only static routing

Links: R1–R5 (`10.0.51.0/30`), R5–R4 (`10.0.54.0/30`). Tunnel: R1–R4, `172.16.14.0/30`.

### Lab Objectives

1. **Outbound protection:** build a GRE-over-IPsec tunnel between R1 and R4 across the WAN.
2. **A Break:** R5's MTU is lower than normal, an *informative* failure appears, which can turn into a *silent* blackhole.
3. **The Fix:** size the tunnel MTU and clamp TCP MSS

### 1. Building the WAN and the Tunnel

R5 has been addressed according to the topology diagram and configured with the following static routes:
```
ip route 11.11.11.11 255.255.255.255 10.0.51.1
ip route 44.44.44.44 255.255.255.255 10.0.54.1
```

Below is a sample configuration for the tunnel on R1:

```
crypto isakmp policy 10
 encryption aes 256
 authentication pre-share
 group 14
 exit
crypto isakmp key cisco address 44.44.44.44
crypto ipsec transform-set GRE-T esp-aes 256 esp-sha-hmac
 mode transport
 exit
crypto map GRE-M local-address Loopback1
crypto map GRE-M 10 ipsec-isakmp
 set peer 44.44.44.44
 set transform-set GRE-T
 match address 101

interface Tunnel0
 ip address 172.16.14.1 255.255.255.252
 tunnel source Loopback1
 tunnel destination 44.44.44.44

interface GigabitEthernet2/0
 crypto map GRE-M

access-list 101 permit gre host 11.11.11.11 host 44.44.44.44
ip route 44.44.44.44 255.255.255.255 10.0.51.2
```

Three details decided whether the tunnel works at all:

- **The crypto map goes on the physical interface, not on Tunnel0.** First attempt had it on Tunnel0: the IKE identity became `172.16.14.1` while the peer key expects `11.11.11.11`. In this case `show crypto isakmp sa` stayed empty, `outbound spi: 0x0`, `#pkts encaps: 0`, no error anywhere.
- **The proxy ACL must be GRE between the loopbacks, mirrored on both sides.** One-way ACL = one-way encryption: encaps counters move, decaps never.
- **`tunnel path-mtu-discovery` needs to be added under the configuration of the tunnel interface** : because it allows to copy the inner DF bit to the outer header and let the tunnel learn the path MTU

### 2. Baseline: tunnel smaller than the wire

The interface MTU is logically at 1500 bytes

```ping 172.16.14.2 source Tu0 size 1400 df-bit```

<img width="948" height="172" alt="image" src="https://github.com/user-attachments/assets/23ee662a-aacc-4811-87ae-66d95f1c44eb" />

```show ip int tu0 | include MTU```                  

<img width="193" height="40" alt="image" src="https://github.com/user-attachments/assets/ec74def3-a676-446a-8abd-f11ec80a4c67" />

```show crypto ipsec sa```

<img width="952" height="559" alt="image" src="https://github.com/user-attachments/assets/81fa4ddd-dff4-41c6-9131-e2481caf6947" />

- GRE adds **24 bytes** (20 outer IP + 4 GRE): That's why the MTU of the tunnel was 1476 bytes. 1500 − 24 = 1476.
- ESP (AES-256/SHA-1, transport) overhead: the static display says 42 (`plaintext mtu 1458`), but was found to be lower after mesure

### 3. Incident Stage 1: R5 `ip mtu 1400`

The hardware `mtu` command cannot go below 1500 on this platform (`MTU size in bytes <1500-4470>`), so the impairment uses the L3 check:
Under both WAN interfaces of R5:
```
 ip mtu 1400
```

The DF sweep finds the exact boundary:

```ping 172.16.14.2 source Tu0 size 1338 df-bit```

<img width="1201" height="159" alt="image" src="https://github.com/user-attachments/assets/fe67e74e-2b6b-48b9-be91-0acead357b08" />

```ping 172.16.14.2 source Tu0 size 1339 df-bit```

<img width="1201" height="159" alt="image" src="https://github.com/user-attachments/assets/7cbd62e8-1810-4f19-958c-e6e4f6cbe61f" />

Notice the log `CRYPTO_ENGINE: locally-sourced pkt w/DF bit set is too big, ip->tl=1363, mtu=1362`. Without the `tunnel path-mtu-discovery` command, it wouldn't appear

- `ip->tl=1363` = inner 1339 + 24 GRE; `mtu=1362` = the engine limit = **1400 (learned path MTU) − 38 (ESP)**. 

So `1338 + 24 (GRE) + 38 (ESP) = 1400` = R5's MTU   -> passes
And `1339 + 24 (GRE) + 38 (ESP) = 1401` > 1400       -> rejected, informatively

This is PMTUD working end to end: R5 dropped the packet *and* sent ICMP Type 3 Code 4; the tunnel learned and now defends locally. The learning is visible in the **IPsec SA**, not the interface (`show ip int tu0` still says 1476 because that value is static config):

| `show crypto ipsec sa` | After `clear crypto sa` | After the 1339 df-bit ping |
|---|---|---|
| `path mtu` | 1500 | **1400** |
| `plaintext mtu` | 1458 | **1362** |

### 4. Incident Stage 2: the blackhole

On both R5's WAN interfaces, lets there is the command below applied:
```
 no ip unreachables
```

After wiping the tunnel's memory (the learned MTU lives in the SA) and retry the ping with this time a size of 1400 bytes:

```
R1# clear crypto sa
R1# ping 172.16.14.2 source Tu0 size 1400 df-bit
```

<img width="401" height="92" alt="image" src="https://github.com/user-attachments/assets/7ff2ce21-647b-4528-b265-57be2d999f3f" />

See what we get. Nothing. 
- A blackhole signature: **pure timeouts**, no logs
- `path mtu` **stuck at 1500** (the fresh SA cannot learn) The failure repeats forever. Inner packets of ~1339–1438 bytes pass R1's checks, go out encrypted at ~1500 (GRE encapsulation + ESP encrytion), exceed R5's 1400 and die with zero signal. Small packets still flow, nothing logs. Users could say "some transfers work, others just hang."

### 5. The Fix: Size the Tunnel, Clamp the MSS

Both dynamic defenses (PMTUD learning, R5's ICMP) need the network's cooperation. The fix removes that dependency:
On R1 and R4, under the configuration of the tunnel interface: 
```
 ip mtu 1300
 ip tcp adjust-mss 1260
```

- **`ip mtu 1300`** protects everything transiting the tunnel: oversized inner packets are rejected locally, before GRE, before encryption, no ICMP needed.
- **`ip tcp adjust-mss 1260`** protects the hosts: they negotiate MSS 1460 on their 1500-MTU LANs and know nothing about the tunnel. Their handshake passes (small packets), then full-size segments die in the blackhole. The clamp rewrites the MSS in the SYN so endpoints never exceed 1260 payload: 1260 + 20 TCP + 20 IP = **1300 = the tunnel's `ip mtu`**.
- **Why 1300 and not the measured 1338?** 1338 has zero margin and is only valid while ICMP flows. 1300 + 24 + 38 = 1362 ≤ 1400 with 38 bytes of margin: if the provider (R5) lowers MTU further, the tunnel still fits.

### Important Considerations

- **MSS clamping** (`ip tcp adjust-mss`) only protects TCP whose SYN crosses the router; UDP relies on `ip mtu` alone. General rule when the path MTU is unknowable: `ip mtu` caps the tunnel, clamping caps the hosts, both are local condiguration.
- GNS3 does not enforce the 1500-byte physical MTU on emulated links (a 1476-byte inner ping left as ~1542 bytes on the wire and passed). It didn't feel right at first but yeah its a *simulation*

### Lab Environment

- **Platform:** GNS3
- **Routing Protocol:** static (WAN) — BGP unchanged on the R1/R4/R2 side
- **Tunnel:** GRE over IPsec (IKEv1, pre-shared key, ESP transport mode, AES-256/SHA-1)
- **Router Image:** `c7200-adventerprisek9-mz.153-3.XB12.image`

The GNS3 project file is available for download.
