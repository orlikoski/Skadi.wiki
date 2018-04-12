Installing Skadi Pack: Secure Networking
This installation will do the following:
  - Disable IPv6
  - Install and configure Nginx reverse proxy for TimeSketch, Kibana, and Cerebro websites
  - Install and configure all prerequisits to install valid TLS/SSL certificates from Letsencrypt
  - Provide single command required to enable TLS/SSL encryption on all three websites

In order to continue a domain name needs to provided and the Kibana, Cerebro, and TimeSketch websites will be setup as sub-domains
For testing and home/student use it is recommended to use a 'xip.io' domain. Read more about it here: http://xip.io/

Example Domain: 'mydomain.com'
Results in the following:
   - 'kibana.mydomain.com'
   - 'cerebro.mydomain.com'
   - 'timesketch.mydomain.com'

All of this can be changed in the following files:
   - /etc/nginx/sites-available/kibana
   - /etc/nginx/sites-available/cerebro
   - /etc/nginx/sites-available/timesketch


All usernames and passwords are made dynamically at run time
These are displayed at the end of the script (record them for use)

*********** WARNING ***********
root or sudo privileges are required for this installation
*********** WARNING ***********
