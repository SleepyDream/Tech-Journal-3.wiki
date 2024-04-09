* REMEMBER THIS COMMAND TO INSTALL THE NECESSARY PARTS
sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd
* After that, enter this to join the domain
* `realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local`
* Then check it with this
* `realm list`
* To log in with a domain account, use the username "name@domain.local"