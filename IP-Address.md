# Find the Internal IP Address
The internal IP address is set to DHCP and to find it type:  
```
ifconfig -a
```
# Find External IP Address
To find the external IP address of a publicly hosted VM type:
```
dig +short myip.opendns.com @resolver1.opendns.com
```
