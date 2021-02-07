# Week 2: Subnet Design in Packet Tracer

### Part 1: VLANs
VLANs can be configured in Packet Tracer can be configured via using the "switching database" tab in the switch config menu. Add a number to correspond to a name for the VLAN. Once this has been configured, Ethernet port's on the switch can be configured to a certain VLAN in the config menu under that Ethernet port.  <br><br>In order to configure multiple ports at one time, use the CLI commands 
`(config)interface range FastEthernet 0/x-y`
`(config-if-range)switchport access vlan x `

Configuring IP addresses for machines is pretty easy, just make sure you configure your default gateway, and map out the subnets beforehand.

Configure ports on the switches to act as trunk ports on the multilayer and single layer switches, to allow communication between VLANs. 


### Part 2: Routing
Multilayer switches have routing capabilities. Use the command line to configure the routing based on the VLAN, and set the switch acting as the router to act as the default for each VLAN.
`(config)ip routing (turns on routing on multilayer switches)`
`(config)interface vlan 100 (brings you into vlan interface config mode)`
`(config-if)ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)`

Perform this configuration for each VLAN, which should allow every device on all VLAN's to communicate with each other.