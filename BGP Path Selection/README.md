## BGP Traffic Engineering: Local Preference & AS-Path Prepending

The architecture builds on the previous one.

<img width="711" height="320" alt="image" src="https://github.com/user-attachments/assets/a60b8a6c-184a-4291-a1d7-b067c2fb3ec9" />


- **AS 12001:** R1: Upstream A
- **AS 12002:** R2: Border Router, R3: Internal Router
- **AS 12003:** R4: Upstream B

R1 and R4 are both connected to R2, and an additional eBGP session between R1 and R4 allows them to exchange routes.
R4 advertises its lo0 `1.1.1.1` (same as R1) and lo1 `44.44.44.44`
R1 advertises its lo1 now `11.11.11.11`

### Lab Objectives

This lab demonstrates how BGP attributes can be used to influence traffic flow in a multi-homed network.

1. **Outbound Traffic Engineering:** Make AS `12002` prefer Upstream A (R1) when reaching external destinations.
2. **Inbound Traffic Engineering:** Encourage external networks to reach AS `12002` through Upstream B (R4).

### 1. Outbound Traffic Engineering: Local Preference

**Issue:** By default, BGP selects the best path according to its best-path selection algorithm. Without an explicit routing policy, AS `12002` may not use the upstream link we want for outgoing traffic.
Local Preference is a BGP attribute used within an Autonomous System to influence which exit point is preferred for outbound traffic. A higher Local Preference value is preferred.

**The Fix:** We configured a route-map on R2 to assign a Local Preference of `200` (`100` is the default) to routes received from Upstream A (R1).

```
route-map R2-UPSTREAM-A permit 10
 set local-preference 200

router bgp 12002
 address-family ipv4
  neighbor 10.0.12.1 route-map R2-UPSTREAM-A in
```

**Verification:**

```cisco
show ip bgp
```
<img width="505" height="199" alt="Capture d&#39;écran 2026-12-01 164608" src="https://github.com/user-attachments/assets/59b74882-ff88-4ea1-9462-647604d26a4a" />

The result is that R2 will prefers the route to `1.1.1.1/32` learned through R1, because its Local Preference is `200` instead of `100`. So Outbound traffic from AS `12002` destined for `1.1.1.1/32` will use R1 as its preferred exit point.

### 2. Inbound Traffic Engineering: AS-Path Prepending

**Issue:** Controlling inbound traffic is different from controlling outbound traffic. Local Preference is a local attribute and is not propagated to external AS. Therefore, changing Local Preference on R2 cannot directly influence how external networks choose their paths toward AS `12002`.
When a route is advertised through eBGP, the advertising router adds its own AS number to the beginning of the AS_PATH attribute.
BGP generally prefers a shorter AS_PATH when the preceding best-path criteria are equal.

**The Fix:** We configured AS-Path Prepending on R2 when advertising the internal prefix `3.3.3.3/32` to Upstream A (R1).

This artificially increases the AS_PATH length of the direct path through R1, making the alternative path through R4 more attractive.

```
route-map R2-UPSTREAM-BACK-A permit 10
 set as-path prepend 12002 12002

router bgp 12002
 address-family ipv4
  neighbor 10.0.12.1 route-map R2-UPSTREAM-BACK-A out
```

**Expected AS_PATH comparison at R1:**

| Available path | AS_PATH |
|---|---|
| Directly through R2 | `12002 12002 12002` |
| Through R4 | `12003 12002 ` |

The direct path contains the additional AS repetitions introduced by the prepend (`12002 12002`). Assuming other relevant BGP attributes and policies are equal, R1 should prefer the shorter path through R4.

**Verification:**

```cisco
show ip bgp
```
<img width="514" height="173" alt="image" src="https://github.com/user-attachments/assets/a33f61ca-ae2c-4be4-9b95-96423e6d0aba" />

**Result:** External traffic destined for `3.3.3.3/32` is encouraged to enter AS 12002 through R4 rather than directly through R1.

As you can see in this trace route command from the internal router, this ping goes to R2 (`10.0.23.2`) and then to R1 (`10.0.12.1`)

<img width="323" height="74" alt="Capture d&#39;écran 2026-12-01 165250" src="https://github.com/user-attachments/assets/1eb8c004-5cb7-4215-a902-63e03cb9c35e" />

But from R1, the ping goes to R4 (`10.0.13.2`), to R2 (`10.0.42.2`) and then to the internal router (`10.0.23.1`)
<img width="320" height="86" alt="Capture d&#39;écran 2026-12-01 165353" src="https://github.com/user-attachments/assets/9a3cd5f4-058a-4699-8d91-1ac49795d388" />

## Proof by Removal

We will verify that AS-Path Prepending is responsible for making R1 prefer the path through R4.

Remove the prepend on R2 and refresh the advertisements:

```
router bgp 12002
 address-family ipv4
  no neighbor 10.0.12.1 route-map R2-UPSTREAM-BACK-A out
clear ip bgp 10.0.12.1 soft out
```

On R1, as you can see the best path is the one to R2:

<img width="508" height="176" alt="Capture d&#39;écran 2026-12-01 165906" src="https://github.com/user-attachments/assets/db9cd98e-f1ab-45ae-94b5-5817d4fcb5f8" />

Without the traffic engineering, the ping from R1 to `3.3.3.3` would have gone directly to R2 because R1 receives the `3.3.3.3/32` from 2 different sources : R2 with AS PATH `12002` (Best Path) and R4 with AS PATH `12003 12002`.

A traceroute from R1 to 3.3.3.3 now follows the direct path through R2.

<img width="286" height="75" alt="Capture d&#39;écran 2026-12-01 170013" src="https://github.com/user-attachments/assets/41025009-b392-4a9f-aa4f-bed1f7dc49a8" />

When AS Prepending reconfigured, you should see that R1 prefers going through R4 to reach `3.3.3.3/32` again, like what we had in the begining

### Conclusion
Conclusion: Removing the prepend makes R1 prefer R2. Restoring it makes R1 prefer R4 again. This confirms the impact of AS-Path Prepending on inbound traffic engineering.

### Important Considerations

- Local Preference influences outbound path selection within an AS.
- AS-Path Prepending influences how external ASes may select an inbound path.
- BGP best-path selection considers multiple attributes. AS-Path length alone does not guarantee the selected route.
- Route-maps must be applied in the correct direction: `in` for received routes and `out` for advertised routes.
- The additional eBGP session between R1 and R4 is necessary in this topology to demonstrate the alternative path.

### Lab Environment

- **Platform:** GNS3
- **Routing Protocol:** BGP (eBGP and iBGP)
- **Internal Routing Protocol:** OSPF
- **Router Image:** `c7200-adventerprisek9-mz.153-3.XB12.image`

The GNS3 project file is available for download.

