## Commands
### sudo yum install httpd

### sudo systemctl enable httpd
### sudo systemctl start httpd
### sudo systemctl status httpd

### remove welcome.conf
/etc/httpd/conf.d
sudo rm -i welcome.conf

### Create index.html
/var/www/html
sudo echo "Welcome to my server!" > index.php

