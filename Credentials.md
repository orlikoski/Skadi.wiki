# OVF Installation  
[Link to Guide](https://github.com/rough007/CCF-VM/wiki/Installation:-Static-OVF-and-GCP-images)  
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


# OpenSSL Signed Installation
[Link to Guide](https://github.com/orlikoski/skadi/wiki/Installation:-OpenSSL-Signed-Installation-Guide)  
Strong credentials (for anything that requires them) are dynamically created at run-time and displayed at the end of the installation script for those that users requires (such as the initial TimeSketch username and password).

### Example of Credentials:
```
TimeSketch Initial User Information (reset with 'tsctl add_user -u skadi_+OYP -p <password>')
Username: skadi_+OYP
Password: aBBK08AivjP3v9CuGtNksdYdYbN1Fyu6La4noOodggk=
```


# Secure Networking Credentials    
[Link to Guide](https://github.com/orlikoski/skadi/wiki/Secure-Networking)  
Strong credentials for the reverse proxy of are dynamically created at run-time and displayed at the end of the installation script for Kibana, TimeSketch and Cerebro.
