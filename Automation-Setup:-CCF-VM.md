UNDER CONSTRUCTION

The first step is to create an automation group and a new user to put in that group  

```
sudo addgroup automationadmin # Create automation group
sudo adduser ottomate --disabled-password --shell /bin/bash # Create automation user: follow prompts to enter password and user information
sudo usermod -aG automationadmin ottomate # Add user to automation group
```  
Create user `/home/ottomate/.ssh/` directory  
```
sudo mkdir -p /home/ottomate/.ssh/
sudo chmod 700 /home/ottomate/.ssh/
```
Create RSA key and as `/tmp/otto_rsa` (private key) and `/tmp/otto_rsa.pub` (public key)
```
ssh-keygen -t rsa -b 4096 -C ottomate -f /tmp/otto_rsa # Enter strong password 2x and record it
chmod 600 /tmp/otto_rsa
chmod 644 /tmp/otto_rsa.pub
sudo chown ottomate:ottomate /tmp/otto_rsa.pub
```  
Append public key from `/tmp/otto_rsa.pub` into `/home/ottomate/.ssh/authorized_keys`  
```
echo command=\"/usr/local/bin/rc.py \$SSH_ORIGINAL_COMMAND\#\*\",no-port-forwarding,no-X11-forwarding,no-agent-forwarding,no-user-rc $(cat /tmp/otto_rsa.pub) |sudo tee -a /home/ottomate/.ssh/authorized_keys
sudo chown ottomate:ottomate /home/ottomate/.ssh/authorized_keys
sudo chmod 644 /home/ottomate/.ssh/authorized_keys
```