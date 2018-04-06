# [Static Image Installation](https://github.com/rough007/CCF-VM/wiki/Installation:-Static-OVF-and-GCP-images)  
## **Skadi 2018.1**
### Operating System and TimeSketch Credentials
```
Username: skadi
Password: skadi
```

## **CCF-VM versions 1 through 3**
### Operating System and TimeSketch Credentials
```
Username: cdqr  
Password: Changemen0w!
```


# [OpenSSL Signed Installation](https://github.com/rough007/CCF-VM/wiki/Installation:-OpenSSL-Signed-Installation-Guide)
Strong credentials (for anything that requires them) are dynamically created at run-time and displayed at the end of the installation script for those that users requires (such as the initial TimeSketch username and password).

### Example of Credentials:
```
TimeSketch Initial User Information (reset with 'tsctl add_user -u cdqr_+OYP -p <password>')
Username: cdqr_+OYP
Password: aBBK08AivjP3v9CuGtNksdYdYbN1Fyu6La4noOodggk=
cdqr@ccf-vm:~$
```


# [Secure Networking Credentials (Kibana, TimeSketch, Cerebro behind Reverse Proxy)](https://github.com/rough007/CCF-VM/wiki/Secure-Networking)
Strong credentials for the reverse proxy are dynamically created at run-time and displayed at the end of the installation script for Kibana, TimeSketch and Cerebro.
