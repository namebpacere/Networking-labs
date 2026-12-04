## iBGP Next-Hop Blackhole
The architecture is as shown

<img width="636" height="296" alt="image" src="https://github.com/user-attachments/assets/033d1e3d-9fe3-4633-bb36-d338af087037" />

**Issue:** Users behind the internal router cannot reach the external test address (`1.1.1.1/32`, which is R1's loopback), even though the BGP neighbor sessions are up.
  
**BGP Table State:** The route `1.1.1.1/32` appears in the internal router's BGP database (its list of learned routes), but is not marked as usable (`>` best path is missing) because the "next-hop" IP is marked inaccessible. As you can see on the picture, the next hop is R1's ip on the eBGP link to R2 and the internal router has no route to reach that ip.

`show ip bgp` and `show ip bgp 1.1.1.1` results on the internal router (R3) : 

<img width="1146" height="443" alt="image" src="https://github.com/user-attachments/assets/e1a0a99c-27b5-43fa-a8c4-862974dcd6c7" />

**Routing Table (RIB) State:** Because the next-hop cannot be reached, the route is not added to the RIB, causing a "blackhole".
   
   <img width="551" height="72" alt="image" src="https://github.com/user-attachments/assets/12d7d23c-41b2-4149-b55f-f5796cb7df67" />

When a border router learns a route from an outside network (eBGP) and shares it with an internal router in the same network (iBGP), it keeps the outside router's IP as the next-hop by default.

**Missing Path:** The internal routing protocol (IGP, such as OSPF in this case) was not configured to advertise the link between the border router and the outside router. This could have solve the issue but we think that this was not the best way to correct it for all cases.

So BGP refuses to put a route into the active routing table if the next-hop IP is unreachable, preventing broken forwarding paths.

 **The Fix:** Configured `next-hop-self` on the border router (R2) for its internal BGP neighbor so it replaces the outside next-hop with its own internal IP address.
And that's the command :
`neighbor 10.0.23.1 next-hop-self` (has to be inside the ipv4 address familly though)

**Verification:** After refreshing BGP:
Command :
`clear ip bgp 10.2.23.1 soft out` (in priveleged exec mode)
the internal router had a route to the external test address which was 1.1.1.1, R1's loopback and was marked usable because the next hop was now R2's 10.0.23.2.

<img width="547" height="131" alt="image" src="https://github.com/user-attachments/assets/ecb75c14-be73-4e7d-96b7-cfd770797053" />

The internal router learns the route to R1 via iBGP from R2 and R1 learns about R3 from R2's advertised network (10.0.23.0/30, for this lab).

<img width="519" height="74" alt="image" src="https://github.com/user-attachments/assets/013650f1-eb8e-486a-b118-ababe9e3fc88" />

**Prevention: Always configure `next-hop-self` on border routers sending external routes to internal BGP peers, and keep external link subnets out of the internal routing protocol.**

### Lab Environment

- **Platform:** GNS3
- **Routing Protocol:** BGP (eBGP and iBGP)
- **Internal Routing Protocol:** OSPF
- **Router Image:** `c7200-adventerprisek9-mz.153-3.XB12.image`

The GNS3 project file is available for download.
