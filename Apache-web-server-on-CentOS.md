* Start off by installing httpd with yum
* Make sure to add HTTP and HTTPS to the firewall with this
firewall-cmd --add-service=HTTP --permanent
firewall-cmd --add-service=HTTPS --permanent
firewall-cmd --reload
* /var/www/html/ is where content will be displayed on the site