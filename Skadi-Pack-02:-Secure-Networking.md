# UNDER CONSTRUCTION
This has not been tested with Skadi 2019 and due to the significant differences this needs to be reworked and tested

# Installing Skadi Pack: Secure Networking  
Updates and configures the firewall to allow `http`, `https`, and `ssh` through an authenticated Nginx reverse proxy. Changes the Skadi default credentials for TimeSketch, Kibana and Cerebro (created dynamically at run time). It also provides the option to add encryption with valid TLS/SSL certificates through [Letsencrypt](https://letsencrypt.org)

## Download and execute the installation script with the following commands
```
wget -O /tmp/secure_network.sh https://raw.githubusercontent.com/orlikoski/Skadi/master/scripts/secure_network.sh
bash /tmp/secure_network.sh
```

## This installation will do the following:
  - Set an official server name in the reverse proxy configuration
  - Change the default passwords for TimeSketch, Kibana and Cerebro (created dynamically at run time)
  - Install and configure all prerequisits to install valid TLS/SSL certificates from Letsencrypt
  - Provide single command required to enable TLS/SSL encryption

## Choose a Hostname or IP address
In order to continue a hostname or IP address needs to provided and the Kibana, Cerebro, and TimeSketch websites will be setup as child pages.  

Example Domain: `mydomain.com`  
Results in the following:
```
    mydomain.com
    mydomain.com/kibana
    mydomain.com/cerebro
```

Example IP Address: `1.1.1.1`  
Results in the following:
```
    1.1.1.1/
    1.1.1.1/kibana
    1.1.1.1/cerebro
```

The details can be changed in the respective file:
```
    /etc/nginx/sites-available/default
```

All usernames and passwords are changed to be made dynamically at run time
These are displayed at the end of the script (record them for use)

# Post Installation
## Example output
```
The following are now being reverse proxied with authentication at:

Hostname: `<exampledomain.com or IP address>`
  TimeSketch:
   - 'http://<exampledomain.com or IP address>'

  Kibana:
   - 'http://<exampledomain.com or IP address>/kibana'
     - Username: <made dynamically  at run-time>
     - Password: <made dynamically  at run-time>

  Cerebro
   - 'http://<exampledomain.com or IP address>/cerebro'
     - Username: <made dynamically  at run-time>
     - Password: <made dynamically  at run-time>
```  

## Encryption
Encryption is not enabled and it is strongly recommended to enable it

Letsencrypt is installed and able to encrypt these sites but it is not enabled by default.  
A valid, routable FQDN with DNS correctly configured is required to install the valid TLS/SSL certificates.  

To start the encryption setup process type the following and follow the installation prompts  
`sudo certbot --nginx`
