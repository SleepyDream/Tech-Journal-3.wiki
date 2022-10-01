*This will change up until the Assessment*
* SET UP THE FIREWALL FIRST
* Connect everything to the LAN, and only the firewall to both the LAN and WAN
* Set WAN interface to em0 and LAN to em1
* For interface configuration, Upstream Gateway/IPv4 Name Server is 10.0.17.2, and Gateway IP is 10.0.17.107/24 for WAN interface, while it is 10.0.5.2/24 for LAN
* Next, work on wks01 a bit (Login is champuser, password is Ch@mpl@1n!22). Change hostname to wsk01-reece (File Explorer -> This PC -> Right Click for "Properties") and change IP to 10.0.5.100 and gateway/DNS to 10.0.5.2 (Network and Sharing Center -> Ethernet -> Properties).
* After than, go to 10.0.5.2 on a browser and configure PFsense (Login is admin, password is pfsense, also use for console login)
* Hostname: fw1-reece
* Domain: reece.local
* Primary DNS: 8.8.8.8
* RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
* Set Root Password
* Once done, test connectivity by browsing to champlain.edu
* Next up, Domain and DNS on ad01
* Boot up ad01 and do initial configuration (Tell the product key prompt to buzz off, and set admin password)
* Open server manager and configure the IP settings (IP Address:  10.0.5.5 Netmask: 255.255.255.0 Gateway 10.0.5.2 (Make sure fw01 is running). DNS 10.0.5.2) Also allow network discoverability on the network
* Set time to UTC-5:00 Eastern Time and hostname to ad01-reece, then reboot
* Ping google.com to check connectivity
* Go to Server Manager -> Manage -> Add Roles and Features
* Select Active Directory Domain Services->Add Features. Pick Active Directory Domain Services
* Restart destination server, then get to work on something else, like starting up dhcp01
* After reboot, promote the server to a domain controller with the prompt in Server Manager
* Time to make a new forest, name it reece.local. Set a DSRM password to recover things if stuff goes wrong
* Installation will take more time and a reboot, so continue work on dhcp01
* Once installed, login with the Domain Administrator password and account
* DNS should now point to 127.0.0.1 (Itself)
* Go to Server Manager/DNS/AD01 and click DNS Manager
* Right click the reece.local Forward Lookup Zone, and add a new Host (A record)
* Add fw01-reece with the IP 10.0.5.2, and click "Update Associated PTR Record"
* Now add a Reverse Lookup Zone by right clicking the folder named that. Network ID is 10.0.5.
* Give fw01 and ad01 PTR records by going to their A records, unchecking "Update PTR Record", applying, then rechecking it and applying once more
* Now, to add wks01. Go to Server Manager -> AD DS -> AD01-REECE -> Active Directory Users and Computers
* Right Click the Users folder in the domain tab, and add a new User
* Full name is Reece Hoskyns (adm) and logon name is reece.hoskyns-adm. Make sure to uncheck user must change password at next login.
* Right click the new user, and add them to the group Domain Admins
* Create another user, the same as last time but without the adm part, and don't add them to the domain admins
* Now back to wks01, set the DNS server to 10.0.5.5
* Go to Control Panel -> System and Security -> System -> System Properties -> Click the "Change" button
* Domain name is reece, and use that new domain admin account to authenticate the addition
* Once done, restart wks01 and login with the non-admin named account we made
* Ping some of the hostnames to check if DNS works
* Now for DHCP01 (Do this while waiting for ad01 to load things)
* Login with root, password is Ch@mpl@1n!22. Use the command nmtui to configure the interface (Set IPv4 to manual)
* IP Address and Netmask 10.0.5.3/24
* Gateway 10.0.5.2
* DNS 10.0.5.5
* Search Domain reece.local
* Hostname dhcp01-reece
* Now add a named admin user with the following commands:
* useradd reece
* passwd reece
* usermod -aG wheel reece
* Now log in as the named user, NEVER LOG IN AS ROOT
* Try and ping the hostnames and IPs of some of the devices (ping -c1 *IP/hostname* pings only once)
* Add dhcp01 to the DNS records (Do this while setting up DNS in the first place)
* While on ad01, run iexplore.exe and download puTTY. Use this to manage dhcp01 over ssh
* Time to configure DHCP services. Use sudo yum install dhcp to install it on dhcp01 over ssh (Use ssh instead of direct management for dhcp01)
* Become root for a bit with sudo -i and access the dhcp config with nano /etc/dhcp/dhcpd.conf
* Enter the following into the file:
* subnet 10.0.5.0 netmask 255.255.255.0 {
     * option routers 10.0.5.2;
     * option subnet-mask 255.255.255.0;
     * option domain-name "reece.local";
     * option domain-name-servers 10.0.5.5;
     * range 10.0.5.100 10.0.5.150
     * default-lease-time 3600;
     * max-lease-time 14400;
* }
* Save it and enter the command systemctl start dhcpd
* Use systemctl status dhcpd to check the status (MAKE SURE YOU CONFIGURE THE FILE FIRST)
* Use systemctl enable dhcpd to make it start up at boot
* Now enter the following commands to let DHCP through the firewall:
* firewall-cmd --add-service=dhcp --permanent
* firewall-cmd --reload
* Use firewall-cmd --list-all to check if it is correct
* Before leaving root, use nano /etc/ssh/sshd_config to go into SSH config and set PermitRootLogin to no
* Put in exit twice to leave root and PuTTY
* Now, go back to wks01 and go to the IP settings once more. Let it obtain the IP and DNS server automatically
* At long last... Active Directory
* Server Manager -> Tools -> Active Directory Users and Computers
* Create a new organizational unit in the domain named SYS255. Make three more OUs in that named Accounts, Computers, and Groups
* Add users (alice, bob, and charlie) to the Accounts OU, then drag and drop WKS01-REECE from the default Computers folder to the SYS255/Computers folder
* Within SYS255/Groups, make a new group called custom-desktop and add alice and bob to it
* Now, Server Manager -> Tools -> Group Policy Management
* Right click SYS255, and Create a GPO in this domain, and Link it here
* In the scope tab for it, add custom-desktop to the Security Filter, and then remove Authenticated Users and add Domain Computers
* Now, got to the delegation tab, click advanced, then Domain Computers. Set "Apply Group Policy" to Deny. Apply it
* Right click the sys255 group policy, and click edit. Time to nuke the recycle bin
* User Configuration -> Policies -> Administrative Temp... -> Desktop
* Edit Remove Recycle Bin icon to enabled
* Apply it, and close the editor. Now, Create and Link a new GPO within SYS255\Computers. Name it DisableLastLogin.
* Set it to only apply to Domain Computers, and then edit the policy to enable Don't Display Last Signed-in (Computer Configuration -> Policies -> Windows Settings -> Security Settings -> Local Policies -> Security Options)
* Apply it... And you should be clear