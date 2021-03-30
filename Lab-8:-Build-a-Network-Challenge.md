## Build a Network challenge

### Configuring BGP
The primary process for configuring BGP is similar to ospf on cisco devices. First, set up the BGP by giving it a *unique* number to signify it (called an AS) using `router bgp *ASNumber*`
<br>
Then, you must identify all immediate router neighbors on your device as another AS number, using `neighbor *ip_address* remote-as *ASNumber*`
<br>
Once this has been done, the router must advertise a network. Note that in bgp, only one router can advertise a given network, using `network *ip_address* mask *subnet_mask*`
<br>
repeat these steps for all routers using bgp and routers and devices should be communicating properly.