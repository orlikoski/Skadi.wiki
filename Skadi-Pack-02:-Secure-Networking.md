# Installing Skadi Pack: Secure Networking  
This add-on pack is used to upgrade the default Skadi 2019.1 installation to use either self-signed or Letsencrypt provided TLS certificates. 

The first portion of this script uses mkcert to install self-signed TLS certificates and configures the Skadi server to use TLS encryption. It then installs and configures protection from brute force authentication attacks through the use of Fail2Ban. It is configured to monitor and protect the SSH and Nginx Proxy authentication attempts.

The second portion of the script is optional. It will use Certbot to obtain Letsencrypt validated TLS certificates and then replaces the existing self-signed certificates


### Use the following commands to start `secure_networking.sh` :  
```
cd /opt/Skadi
sudo git pull
sudo bash /opt/Skadi/scripts/secure_networking.sh
```

### This installation will do the following:
  - Ask for and validate hostname to use
  - Use git to update /opt/Skadi/ master branch
  - Update Nginx to use the hostname provided
  - Use mkcert to create  and install self-signed certs
  - Setup and configure fail2ban

## Important Notes
The generation of the DHParam key takes a long time. Be patient.

# Self Signed vs Letsencrypt Certificates
At the end of the first phase of the script installs Self Signed certificates. This is perfectly fine for home and lab use.

Internet facing, publicly accessible machines (such as cloud instances) should continue to the second phase where valid TLS certificates are issued from Letsencrypt replace the self signed certificates.

### Make a Choice
When the script is at this point choose `yes` or `no`
```
Would you like to install valid TLS certs using Certbot via
ACME and Letsencrypt?

CAUTION: A FQDN (example: myhost.mydomain.com) with working DNS
is required in order for Letsencrypt to access it via the Internet and
complete the installation process.

Type Yes to continue or No to stop the script: 
```

# Use the following commands to start `install_tls_certs.sh` (if running separately):  
```
cd /opt/Skadi
sudo git pull
sudo bash /opt/Skadi/scripts/install_tls_certs.sh
```
### Questions
There will be questions to answer and provide the information to continue
```
Enter email address (used for urgent renewal and security notices) (Enter 'c' to
cancel):
```
and
```
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Would you be willing to share your email address with the Electronic Frontier
Foundation, a founding partner of the Let's Encrypt project and the non-profit
organization that develops Certbot? We'd like to send you email about our work
encrypting the web, EFF news, campaigns, and ways to support digital freedom.
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
(Y)es/(N)o:
```





