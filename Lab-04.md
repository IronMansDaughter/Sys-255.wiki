********Lab Summary:********

This lab was all about us setting up DHCP through our ad01 vm and ssh-ing into our linux server in order to make the correct configurations. We used out windows workstation in order to switch out IP configurations to DHCP. Other than that we also were tasked with finding how to change the default lease time. In order to change this you must enter your vim file for DHCP config and then type the two lines "default-lease-time 3600;" next line "max-lease-time 14400;". The numbers are how many second the lease may last, so for this example I set the default time to 1 hour and the max lease time to 4 hours. That way when the time is up the user's IP expires and they get a new one. 

********3 Items related to DHCP w/ wireshark:********
1. UDP(user datagram protocol)- 

"DHCP cannot use TCP as the transport protocol because TCP requires both end-points to have unique IP addresses. At the time a host is required to use DHCP, it does not have an IP address it can source the packets from, nor does it have the IP address of the DHCP server. So it uses 0.0.0.0 as the source IP address and 255.255.255.255 (broadcast) as the destination IP address. These IP addresses are not valid host IP addresses and can be used by multiple clients at any time. So a TCP connection wouldn't be "unique" for lack of a better term."

guidevguidev                    51911 gold badge55 silver badges1313 bronze badges, et al. “Why Does DHCP Use UDP and Not TCP?” Network Engineering Stack Exchange, 1 May 1967, https://networkengineering.stackexchange.com/questions/64401/why-does-dhcp-use-udp-and-not-tcp#64402. 

2. DNS(domain name system)
3. SSDP(simple service discovery protocol)