## IP Address
The IP address is set to DHCP

## Credentials
### [Static Image Installation](https://github.com/rough007/CCF-VM/wiki/Installation:-Static-OVF-and-GCP-images)  
*  Credentials (for anything that requires them):
    *  Username: cdqr
    *  Password: Changemen0w!

### [OpenSSL Signed Installation](https://github.com/rough007/CCF-VM/wiki/Installation:-OpenSSL-Signed-Installation-Guide)
Strong credentials (for anything that requires them) are dynamically created at run-time and displayed at the end of the installation script for those that users requires (such as the initial TimeSketch username and password).

### Secure Networking Credentials (Kibana, TimeSketch, Cerebro behind Reverse Proxy)
Strong credentials for the reverse proxy are dynamically created at run-time and displayed at the end of the installation script for Kibana, TimeSketch and Cerebro.


## Accessing Web Interfaces

### With Reverse Proxy (Secured with unique username and passwords for each)
**Note: `your-domain.com` is the same as entered when [secure_network.sh](https://github.com/rough007/CCF-VM/blob/master/scripts/secure_network.sh) was run and "Secure" means that `sudo certbot --nginx` was run at the end to setup valid SSL certificates**
*  Access Kibana instance: 
    *  Secure  : `https://kibana.your-domain.com`
    *  Unsecure: `http://kibana.your-domain.com`
*  Access TimeSketch instance: 
    *  Secure  : `https://timesketch.your-domain.com`
    *  Unsecure: `http://timesketch.your-domain.com`
*  Access Cerebro (ElasticSearch management instance): 
    *  Secure  : `https://cerebro.your-domain.com`
    *  Unsecure: `http://cerebro.your-domain.com`

### No Reverse Proxy (Direct Access without security)
**Note: This is not recommended for Cloud instances or anything that is accessed through the internet**
*  Access Kibana instance: 
    *  http://\<CCF-VM IP address or localhost\>:5601
*  Access TimeSketch instance: 
    *  http://\<CCF-VM IP address or localhost\>:5000
*  Access Cerebro (ElasticSearch management instance): 
    *  http://\<CCF-VM IP address or localhost\>:9000

