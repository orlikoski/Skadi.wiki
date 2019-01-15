# Installing Skadi Pack: Secure Networking  
This add-on pack is used to upgrade the default Skadi 2019.1 installation to use either self-signed or Letsencrypt provided TLS certificates. 

The first portion of this script uses mkcert to install self-signed TLS certificates and configures the Skadi server to use TLS encryption. It then installs and configures protection from brute force authentication attacks through the use of Fail2Ban. It is configured to monitor and protect the SSH and Nginx Proxy authentication attempts.

The second portion of the script is optional. It will use Certbot to obtain Letsencrypt validated TLS certificates and then replaces the existing self-signed certificates


Use the following commands to start the script :  
```
cd /opt/Skadi
sudo git pull
sudo bash /opt/Skadi/scripts/secure_networking.sh
```

# This installation will do the following:
  - Ask for and validate hostname to use
  - Use git to update /opt/Skadi/ master branch
  - Update Nginx to use the hostname provided
  - Use mkcert to create  and install self-signed certs
  - Setup and configure fail2ban

# Installing Skadi Pack: Secure Networking
```
This installation will do the following:
  - Install and configure all prerequisites for mkcert to issue valid self-signed TLS certs
Press any key to continue... or CTRL+C to exit (nothing has been installed)
```

# Please enter the FQDN, IP address, or routable hostname to use (cannot be blank)
```
10.0.2.15
Already up-to-date.
Stopping Nginx Docker
nginx

# Setting Up Nginx using 10.0.2.15

Make the required directories and clean out existing nginx config files
Customizing /etc/nginx/conf.d/skadi_TLS.conf
Adding /etc/nginx/conf.d/ssl.conf
Creating DHPARAM key
This will take a while, the dots are the progress meter. If they are still being added, it's working
Generating DH parameters, 4096 bit long safe prime, generator 2
This is going to take a long time
..................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................
# Nginx configuration for enabling TLS is complete
```

# Installing mkcert
```
Get:1 http://security.ubuntu.com/ubuntu xenial-security InRelease [107 kB]
Hit:2 https://download.docker.com/linux/ubuntu xenial InRelease                 
Hit:3 http://us.archive.ubuntu.com/ubuntu xenial InRelease                      
Hit:4 http://ppa.launchpad.net/gift/stable/ubuntu xenial InRelease             
Get:5 http://us.archive.ubuntu.com/ubuntu xenial-updates InRelease [109 kB]    
Get:6 http://us.archive.ubuntu.com/ubuntu xenial-backports InRelease [107 kB]
Get:7 http://us.archive.ubuntu.com/ubuntu xenial-updates/main amd64 Packages [902 kB]
Get:8 http://us.archive.ubuntu.com/ubuntu xenial-updates/main i386 Packages [794 kB]
Fetched 2,019 kB in 2s (687 kB/s)                        
Reading package lists... Done
Building dependency tree       
Reading state information... Done
33 packages can be upgraded. Run 'apt list --upgradable' to see them.
Reading package lists... Done
Building dependency tree       
Reading state information... Done
libnss3-tools is already the newest version (2:3.28.4-0ubuntu0.16.04.4).
0 upgraded, 0 newly installed, 0 to remove and 33 not upgraded.
--2019-01-14 19:39:24--  https://github.com/FiloSottile/mkcert/releases/download/v1.2.0/mkcert-v1.2.0-linux-amd64
Resolving github.com (github.com)... 192.30.253.112, 192.30.253.113
Connecting to github.com (github.com)|192.30.253.112|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://github-production-release-asset-2e65be.s3.amazonaws.com/138547797/864fb900-11e7-11e9-93ce-cf2786797ed1?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20190115%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20190115T003924Z&X-Amz-Expires=300&X-Amz-Signature=8b96c461ee6ffb5ec0fcc96f92078cfa6ba6b5aa7e4e62c945848859d22a2c6b&X-Amz-SignedHeaders=host&actor_id=0&response-content-disposition=attachment%3B%20filename%3Dmkcert-v1.2.0-linux-amd64&response-content-type=application%2Foctet-stream [following]
--2019-01-14 19:39:24--  https://github-production-release-asset-2e65be.s3.amazonaws.com/138547797/864fb900-11e7-11e9-93ce-cf2786797ed1?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAIWNJYAX4CSVEH53A%2F20190115%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20190115T003924Z&X-Amz-Expires=300&X-Amz-Signature=8b96c461ee6ffb5ec0fcc96f92078cfa6ba6b5aa7e4e62c945848859d22a2c6b&X-Amz-SignedHeaders=host&actor_id=0&response-content-disposition=attachment%3B%20filename%3Dmkcert-v1.2.0-linux-amd64&response-content-type=application%2Foctet-stream
Resolving github-production-release-asset-2e65be.s3.amazonaws.com (github-production-release-asset-2e65be.s3.amazonaws.com)... 52.216.239.179
Connecting to github-production-release-asset-2e65be.s3.amazonaws.com (github-production-release-asset-2e65be.s3.amazonaws.com)|52.216.239.179|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 4468473 (4.3M) [application/octet-stream]
Saving to: ‘/usr/local/bin/mkcert’

/usr/local/bin/mkcer 100%[===================>]   4.26M  6.32MB/s    in 0.7s    

2019-01-14 19:39:25 (6.32 MB/s) - ‘/usr/local/bin/mkcert’ saved [4468473/4468473]
```

# Mkcert has been installed
```
Creating Self Signed Certificates for 127.0.0.1 localhost 10.0.2.15 ::1

Using the local CA at "/home/skadi/.local/share/mkcert" ✨

Created a new certificate valid for the following names 📜
 - "127.0.0.1"
 - "localhost"
 - "10.0.2.15"
 - "::1"

The certificate is at "/etc/nginx/certs/10.0.2.15.pem" and the key at "/etc/nginx/certs/10.0.2.15.key.pem" ✅


Certificates were written to /etc/nginx/certs

nginx

Re-building Nginx Docker
redis is up-to-date
kibana is up-to-date
neo4j is up-to-date
cyberchef is up-to-date
postgres is up-to-date
elasticsearch is up-to-date
Recreating nginx ... 
timesketch is up-to-date
Recreating nginx ... done
```

# Installing fail2ban
```
Hit:1 http://us.archive.ubuntu.com/ubuntu xenial InRelease
Get:2 http://security.ubuntu.com/ubuntu xenial-security InRelease [107 kB]
Hit:3 http://us.archive.ubuntu.com/ubuntu xenial-updates InRelease              
Hit:4 http://ppa.launchpad.net/gift/stable/ubuntu xenial InRelease              
Get:5 http://us.archive.ubuntu.com/ubuntu xenial-backports InRelease [107 kB]   
Hit:6 https://download.docker.com/linux/ubuntu xenial InRelease                 
Fetched 214 kB in 1s (109 kB/s)                                                 
Reading package lists... Done
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  python3-pyinotify whois
Suggested packages:
  mailx monit python-pyinotify-doc
The following NEW packages will be installed:
  fail2ban python3-pyinotify whois
0 upgraded, 3 newly installed, 0 to remove and 33 not upgraded.
Need to get 286 kB of archives.
After this operation, 1,474 kB of additional disk space will be used.
Get:1 http://us.archive.ubuntu.com/ubuntu xenial/universe amd64 fail2ban all 0.9.3-1 [227 kB]
Get:2 http://us.archive.ubuntu.com/ubuntu xenial/main amd64 python3-pyinotify all 0.9.6-0fakesync1 [24.7 kB]
Get:3 http://us.archive.ubuntu.com/ubuntu xenial/main amd64 whois amd64 5.2.11 [34.0 kB]
Fetched 286 kB in 0s (494 kB/s)  
Selecting previously unselected package fail2ban.
(Reading database ... 220596 files and directories currently installed.)
Preparing to unpack .../fail2ban_0.9.3-1_all.deb ...
Unpacking fail2ban (0.9.3-1) ...
Selecting previously unselected package python3-pyinotify.
Preparing to unpack .../python3-pyinotify_0.9.6-0fakesync1_all.deb ...
Unpacking python3-pyinotify (0.9.6-0fakesync1) ...
Selecting previously unselected package whois.
Preparing to unpack .../whois_5.2.11_amd64.deb ...
Unpacking whois (5.2.11) ...
Processing triggers for man-db (2.7.5-1) ...
Processing triggers for systemd (229-4ubuntu21.10) ...
Processing triggers for ureadahead (0.100.0-19) ...
Setting up fail2ban (0.9.3-1) ...
Setting up python3-pyinotify (0.9.6-0fakesync1) ...
Setting up whois (5.2.11) ...
Processing triggers for systemd (229-4ubuntu21.10) ...
Processing triggers for ureadahead (0.100.0-19) ...

Configuring Fail2Ban to monitor 'sshd' and 'nginx-auth'
################################
# NGINX AUTH for Elasticsearch
[nginx-auth]

enabled = true
filter  = nginx-auth
action  = iptables-multiport[name=nginx-auth,port="80,443"]
logpath = /var/log/nginx/error.log
################################

Adding nginx-auth.jail to the local config file /etc/fail2ban/jail.local

Configuration Complete. Restarting Fail2Ban service
Docker containers have been restarted and changes applied
```

```
Mkcert is installed and configured to do the following:
  - Install a ROOT CA to the local keystore
  - Generate and apply Self Signed TLS certs for 10.0.2.15, localhost, 
    127.0.0.1, and ::1
```

```
Would you like to install valid TLS certs using Certbot via
ACME and Letsencrypt?

CAUTION: A FQDN (example: myhost.mydomain.com) with working DNS
is required in order for Letsencrypt to access it via the Internet and
complete the installation process.

Type Yes to continue or No to stop the script: No
```






