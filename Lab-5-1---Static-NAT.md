### Create Static NAT in Packet Tracer
On your router, set your inside route using "interface (whatever)" "ip nat inside", then set your outside route "interface (whatever)" "ip nat outside"

Then, set the NAT by telling the router "ip nat inside source static (ip address here) (new NAT address here)