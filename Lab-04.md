* DHCP release packets are sent from a device to itself saying that it removed its current DHCP configurations
* Each DHCP packet specifies what the client's IP is, what the next IP is on the server, and what IP relayed that packet
* When first looking for DHCP configuration, a device will use the IP of 0.0.0.0
* To reset the leases on the DHCP server, check the /var/lib/dhcp/dhcpd.leases file, and either delete the leases that you want to refresh, or delete the whole file and it will reset the leases on all IPs
* /var/log/messages logs all DHCP requests, which is good for logging who is asking for IPs
* /etc/dhcp/dhcpd.conf has the config for the service, which should be configured before starting the service