# Week 2: Subnet Design in Packet Tracer

### Part 1: VLANs
VLANs can be configured in Packet Tracer can be configured via using the "switching database" tab in the switch config menu. Add a number to correspond to a name for the VLAN. Once this has been configured, Ethernet port's on the switch can be configured to a certain VLAN in the config menu under that Ethernet port.  <br></br>In order to configure multiple ports at one time, use the CLI commands 
`(config)interface range FastEthernet 0/x-y`
`(config-if-range)switchport access vlan x `