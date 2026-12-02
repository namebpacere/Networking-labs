# BGP Communities & Route Filtering

The architecture is the same as the previous one.

R2 has been configured with a new loopback: lo2 `22.22.22.22/32`, advertised to neighbors via BGP

- **AS 12001:** R1: Upstream A
- **AS 12002:** R2: Border Router, R3: Internal Router
- **AS 12003:** R4: Upstream B

## Lab Objectives

This lab demonstrates how BGP communities carry routing policy between autonomous systems, and what happens silently when that transport breaks.

## 1. Outbound Tagging: Communities on R2

**Issue:** Applying a different policy per prefix with prefix-lists does not scale. An upstream should not need to know our topology to treat our prefixes correctly; the prefixes should carry their own classification. BGP communities are transitive tags attached to routes for exactly this purpose.

**The Fix:** We classified R2's two loopbacks (`3.3.3.3/32` and `22.22.22.22/32` with a route-map and enabled community transmission toward both upstreams:

```
ip prefix-list LP-100 seq 10 permit 3.3.3.3/32
ip prefix-list LP-200 seq 10 permit 22.22.22.22/32

route-map TO-R1 permit 10
 match ip address prefix-list LP-100
 set community 12002:100
route-map TO-R1 permit 20
 match ip address prefix-list LP-200
 set community 12002:200

router bgp 12002
 address-family ipv4
  network 22.22.22.22 mask 255.255.255.255
  neighbor 10.0.12.1 send-community
  neighbor 10.0.12.1 route-map TO-R1 out
```

## 2. Inbound Policy on R1: Communities Instead of Prefixes

**The Fix:** R1 reads the tags and sets Local Preference accordingly

```
ip community-list LP-50 permit 12002:100
ip community-list LP-200 permit 12002:200

route-map FROM-R2 permit 10
 match community LP-200
 set local-preference 200
route-map FROM-R2 permit 20
 match community LP-50
 set local-preference 50
route-map FROM-R2 permit 30

router bgp 12001
 address-family ipv4
  neighbor 10.0.12.2 route-map FROM-R2 in
```

Without the final `permit 30`, an implicit deny at the end of the route-map would reject every prefix that carries neither community.

## 3. Verification

On R1, both prefixes arrive with their tags and receive their intended Local Preference:

`show ip bgp community`

<img width="467" height="130" alt="Capture d&#39;écran 2026-12-02 183751" src="https://github.com/user-attachments/assets/67e16998-51fe-4f12-8010-ccf3cd278552" />


`show ip bgp 3.3.3.3/32`

<img width="855" height="374" alt="image" src="https://github.com/user-attachments/assets/5d68378e-cc7e-487a-ab22-f0047371e088" />


`show ip bgp 22.22.22.22/32`

<img width="855" height="374" alt="image" src="https://github.com/user-attachments/assets/c729f70c-b2b3-4eab-8c26-da16d9e527df" />


## 4. Incident A: Missing send-community

```
router bgp 12002
 address-family ipv4
  no neighbor 10.0.12.1 send-community
clear ip bgp 10.0.12.1 soft out
```

On R1, the routes arrive, the session stays up, no log is generated but the Communities field is now empty, so `FROM-R2` no longer matches, and Local Preference falls back to the default 100 for both prefixes.

For the `3.3.3.3/32`

<img width="876" height="354" alt="image" src="https://github.com/user-attachments/assets/41975bad-e49e-4b12-9a23-7219b58bcfe8" />

For the `22.22.22.22/32`

<img width="875" height="353" alt="image" src="https://github.com/user-attachments/assets/279f97cf-5247-4d7c-bb73-969555391788" />


That's because communities are optional adn travel in the UPDATE only if `send-community` is configured on the neighbor. 

**Fix:** Simply added `neighbor 10.0.12.1 send-community` + `clear ip bgp 10.0.12.1 soft out` and we fall back to the baseline (3. Verification)

## 5. Incident B: no-export

The well-known community `no-export` instructs the receiving AS to never re-advertise the route to another eBGP peer. R1 uses it to publish `11.11.11.11/32` (lo1) to R2 while forbidding R2 from passing it to R4:

```
ip prefix-list BLK-11 permit 11.11.11.11/32

route-map BLK-11-MAP permit 10
 match ip address prefix-list BLK-11
 set community no-export

router bgp 12001
 address-family ipv4
  neighbor 10.0.12.2 send-community
  neighbor 10.0.12.2 route-map BLK-11-MAP out
```

**Before the policy**, R4 held two paths for `11.11.11.11/32`: the direct one via R1 (`12001`) and the re-advertised one via R2 (`12002 12001`).

On R4 we can see the two paths:

<img width="473" height="212" alt="Capture d&#39;écran 2026-12-02 191447" src="https://github.com/user-attachments/assets/23fb57ca-936c-425e-92a9-bc17df026855" />

**After the policy**, R2 still receives and uses the route (for its own traffic), but never re-advertises it. On R4:

So R4 has now only route to `11.11.11.11/32`, the one he learns directly from R1:
```
show ip bgp 11.11.11.11
```

<img width="416" height="123" alt="Capture d&#39;écran 2026-12-02 194333" src="https://github.com/user-attachments/assets/057cf2f2-8281-4c05-81bf-302f2e6d8f17" />

**Restore:** If we remove the route-map from the neighbor and `clear ip bgp 10.0.12.2 soft out`; R4 sees the second path again.

<img width="473" height="212" alt="Capture d&#39;écran 2026-12-02 191447" src="https://github.com/user-attachments/assets/23fb57ca-936c-425e-92a9-bc17df026855" />


## Conclusion

Communities let an AS carry its routing policy inside its routes instead of hard-coding per-prefix policies on every peer. Two failure modes matter operationally: a missing `send-community`, which silently strips the policy transport, and `no-export`, which is honored by every compliant peer and contains propagation by design.

## Important Considerations

- Communities are optional transitive attributes: without `send-community`, they are stripped and policies keyed on them silently stop matching — no session drop, no log.
- Route-maps end with an implicit deny; a community-based inbound policy needs an explicit final `permit` for untagged routes.
- `no-export` is well-known: it propagates only within the receiving AS (iBGP) and never crosses another eBGP boundary.
- Communities use the format `AS:NN` by convention; they are conventions, not enforced
- 
## Lab Environment

- **Platform:** GNS3
- **Routing Protocol:** BGP (eBGP and iBGP)
- **Internal Routing Protocol:** OSPF
- **Router Image:** `c7200-adventerprisek9-mz.153-3.XB12.image`

The GNS3 project file is available for download.
