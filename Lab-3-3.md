###Important Notes for the Lab 3-3

1. How to create pools
<br>To actually create the pools, go to the services tab on the server, and to DHCP. This will allow you to create pools of potential leasable IPs. Simply enter in the default gateway of the network, the subnet mask, the start lease, and the number of leases available.

2. The serverPool is the default DHCP pool, and cannot be deleted. As such, its best to use it as you default. In the lab, its used for the management network

3. To assign the ip helper, go to the router, enter the command line, use `enable<br>interface vlan x<br>ip helper-address (dhcp address here)`

4. I found this lab to be pretty simple, and didn't encounter any issues. I was curious as the what the TFTP address was.