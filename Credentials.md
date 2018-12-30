# **Default Build Credentials**
These credentials are used for the default build options (Vagrant, OVA/OVF, and Signed Build using default credentials option)
### Operating System, Grafana, Proxy Auth, and TimeSketch Credentials
```
Username: skadi
Password: skadi
```
# Signed Installation
[Link to Guide](https://github.com/orlikoski/skadi/wiki/Installation:-OpenSSL-Signed-Installation-Guide)  
Strong credentials (for anything that requires them) are dynamically created at run-time and displayed at the end of the installation script for those that users requires (such as the initial TimeSketch username and password)

## Example of Run Time Generated Credentials:
```
Username: skadi_+OYP
Password: aBBK08AivjP3v9CuGtNksdYdYbN1Fyu6La4noOodggk=
```


# Secure Networking Credentials    
[Link to Guide](https://github.com/orlikoski/skadi/wiki/Secure-Networking)  
Strong credentials for the reverse proxy of are dynamically created at run-time and displayed at the end of the installation script for the Operating System, Grafana, Proxy Auth, and TimeSketch
