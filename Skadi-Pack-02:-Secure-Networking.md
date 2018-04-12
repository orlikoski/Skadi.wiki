# Installing Skadi Pack: Secure Networking  
Installs and configures the firewall to allow `http`, `https`, and `ssh` through an authenticated Nginx reverse proxy. It also provides the option to add encryption with valid TLS/SSL certificates through [Letsencrypt](https://letsencrypt.org)

## Download and execute the installation script with the following commands
```
wget -O /tmp/secure_network.sh https://raw.githubusercontent.com/orlikoski/Skadi/master/scripts/secure_network.sh
bash /tmp/secure_network.sh
```

## This installation will do the following:
  - Disable IPv6
  - Install and configure Nginx reverse proxy for TimeSketch, Kibana, and Cerebro websites
  - Install and configure all prerequisits to install valid TLS/SSL certificates from Letsencrypt
  - Provide single command required to enable TLS/SSL encryption on all three websites

## Choose a Domain
A domain name needs to provided and the Kibana, Cerebro, and TimeSketch websites will be setup as sub-domains
_**For testing it is possible to use the 'xip.io' domain.**_ Read more about it at [http://xip.io/](http://xip.io/)

Example Domain: `mydomain.com`  
Results in the following:
```
    kibana.mydomain.com
    cerebro.mydomain.com
    timesketch.mydomain.com
```

The details can be changed in the respective files:
```
    /etc/nginx/sites-available/kibana
    /etc/nginx/sites-available/cerebro
    /etc/nginx/sites-available/timesketch
```

All usernames and passwords are made dynamically at run time
These are displayed at the end of the script (record them for use)

# Post Installation
## Example output
```
Nginx reverse proxy setup is complete with the following:
Domain: `mydomain.com`
The following are now being reverse proxied with authentication at:
   - http://kibana.mydomain.com
       - Username: <made dynamically  at run-time>
       - Password: <made dynamically  at run-time>

   - http://cerebro.mydomain.com
       - Username: <made dynamically  at run-time>
       - Password: <made dynamically  at run-time>

   - http://timesketch.mydomain.com
       - Username: <made dynamically  at run-time>
       - Password: <made dynamically  at run-time>
```  

## Encryption
Encryption is not enabled and it is strongly recommended to enable it

Letsencrypt is installed and able to encrypt these sites but it is not enabled by default.  
A valid, routable FQDN with DNS correctly configured is required to install the valid TLS/SSL certificates.  

To start the encryption setup process type the following and follow the installation prompts  
`sudo certbot --nginx`
