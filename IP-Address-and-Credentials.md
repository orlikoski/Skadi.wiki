# IP Address
### Internal
The internal IP address is set to DHCP and to find it type:  
```
ifconfig -a
```
### External
To find the external IP address from the CCF-VM type:
```
dig +short myip.opendns.com @resolver1.opendns.com
```


# Credentials
### [Static Image Installation](https://github.com/rough007/CCF-VM/wiki/Installation:-Static-OVF-and-GCP-images)  
*  Credentials (for anything that requires them):
    *  Username: cdqr
    *  Password: Changemen0w!

### [OpenSSL Signed Installation](https://github.com/rough007/CCF-VM/wiki/Installation:-OpenSSL-Signed-Installation-Guide)
Strong credentials (for anything that requires them) are dynamically created at run-time and displayed at the end of the installation script for those that users requires (such as the initial TimeSketch username and password).

### [Secure Networking Credentials (Kibana, TimeSketch, Cerebro behind Reverse Proxy)](https://github.com/rough007/CCF-VM/wiki/Secure-Networking)
Strong credentials for the reverse proxy are dynamically created at run-time and displayed at the end of the installation script for Kibana, TimeSketch and Cerebro.
