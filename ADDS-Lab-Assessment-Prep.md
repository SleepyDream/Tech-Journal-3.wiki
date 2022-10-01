*This will change up until the Assessment*
*SET UP THE FIREWALL FIRST
*Connect everything to the LAN, and only the firewall to both the LAN and WAN
*Set WAN interface to em0 and LAN to em1
*For interface configuration, Upstream Gateway/IPv4 Name Server is 10.0.17.2, and Gateway IP is 10.0.17.107/24 for WAN interface, while it is 10.0.5.2/24 for LAN
*Next, work on wsk01 a bit. Change hostname to wsk01-reece (File Explorer -> This PC -> Right Click for "Properties") and change IP to 10.0.5.100 and gateway/DNS to 10.0.5.2 (Network and Sharing Center -> Ethernet -> Properties).
*After than, go to 10.0.5.2 on a browser and configure PFsense (Login is admin, password is pfsense, also use for console login)
*Hostname: fw1-reece
*Domain: reece.local
*Primary DNS: 8.8.8.8
*RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
*Set Root Password
*Once done, test connectivity by browsing to champlain.edu
*Next up, Domain and DNS on ad01
*Boot up ad01 and do initial configuration (Tell the product key prompt to buzz off, and set admin password)
*Open server manager and configure the IP settings (IP Address:  10.0.5.5 Netmask: 255.255.255.0 Gateway 10.0.5.2 (Make sure fw01 is running). DNS 10.0.5.2) Also allow network discoverability on the network
*Set time to UTC-5:00 Eastern Time and hostname to ad01-reece, then reboot
*Ping google.com to check connectivity
*



