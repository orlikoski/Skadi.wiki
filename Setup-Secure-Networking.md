# Install Reverse Proxy with Authentication
Place the CCF-VM behind an authenticated reverse proxy with a custom domain name with authentication for Kibana, TimeSketch and Cerebro.  All usernames and passwords are dynamically created at run-time and shown at the end of the script.

Use the [secure_network.sh](https://github.com/rough007/CCF-VM/blob/master/scripts/secure_network.sh) script to install and configure the required components.
Commands to run
```
# Download the script
wget -O /tmp/secure_networks.sh https://raw.githubusercontent.com/rough007/CCF-VM/master/scripts/secure_network.sh 
# Give it execute permissions
chmod +x /tmp/secure_networks.sh
# Run the script and sudo privileges are required to install the components 
/tmp/secure_networks.sh 
```


# Secure the Web UI with HTTPS
Automatically obtain, install and maintain valid SSL/TLS certificates for Kibana, TimeSketch and Cerebro. This step does require that the server has valid DNS entries in order for Letsencrypt to validate the sites as legitimate.

Letsencrypt is installed and able to encrypt these sites. It is not enabled by default  
To start the Letsencrypt setup process type the following and follow the installation prompts:  
```
sudo certbot --nginx
```
