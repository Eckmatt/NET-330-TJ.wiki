### OSPF Setup on Packet Tracer
Setting up OSPF on routers is deceptively simple, as all it requires is telling the routers to set up OSPF, and have them broadcast their networks to all other available routers.
<br>
`router ospf 1`
`network *network_address* *netmask_address* area 0`