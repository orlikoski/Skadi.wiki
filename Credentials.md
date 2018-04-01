# [Static Image Installation](https://github.com/rough007/CCF-VM/wiki/Installation:-Static-OVF-and-GCP-images)  
## Login Credentials:
### Operating System Credentials
**All Versions that have username/password authentication**  
```
Username: cdqr  
Password: Changemen0w!
```
### TimeSketch Credentials  
**CCF-VM version 4**
```
Username: cdqr_ljYY  
Password: VgBxGuX9EY2sq3B6SGVwK6Pror023ottMMzMw53EGDw=  
```
**CCF-VM versions 1 through 3**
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
