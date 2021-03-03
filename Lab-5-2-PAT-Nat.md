### Configure PAT NAT
In order to configure PAT, first make sure NAT is set up on the router and all the addresses configured properly on the router. Then,
`Router(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`
`Router(config)#access-list 1 permit 192.168.0.0 0.0.0.255`
`R1(config)#ip nat inside source list 1 pool test overload`