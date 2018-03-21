# Step One: Create user and group
The first step is to create an automation group and a new user to put in that group for the automation system to use

### Steps to follow
```
sudo addgroup automationadmin # Create automation group
sudo adduser ottomate --disabled-password --shell /bin/bash # Create automation user: follow prompts to enter user information
sudo usermod -aG automationadmin ottomate # Add user to automation group
```  
Create user `/home/ottomate/.ssh/` directory  
```
sudo mkdir -p /home/ottomate/.ssh/
sudo chmod 700 /home/ottomate/.ssh/
```  

# Step Two: Create RSA key
Saved as `/tmp/otto_rsa` (private key) and `/tmp/otto_rsa.pub` (public key). These are very important and sensitive so transport securely.   

[SSH KEY FAQ](https://www.ssh.com/ssh/key/) contains more information on using RSA keys for SSH authentication

The private key + password is how the automation system authenticates to CCF-VM as `ottomate`.
The user will not be able to use password authentication (on purpose)
 
### Steps to follow: 
```
ssh-keygen -t rsa -b 4096 -C ottomate -f /tmp/otto_rsa # Enter strong password 2x and record it
chmod 600 /tmp/otto_rsa
chmod 644 /tmp/otto_rsa.pub
sudo chown ottomate:ottomate /tmp/otto_rsa.pub
```  

# Step Three: Place RSA keys
The public key from `/tmp/otto_rsa.pub` is placed into the `/home/ottomate/.ssh/authorized_keys` file prepended with `command="/var/lib/automation/rc.py $SSH_ORIGINAL_COMMAND",no-port-forwarding,no-X11-forwarding,no-agent-forwarding,no-user-rc <rsa_pub_key>`

This authorized this key pair to authenticate as the `ottomate` user and is only allowed to execute `/usr/local/bin/rc.py $SSH_ORIGINAL_COMMAND`.  It cannot be used to log in as the user. The rights of the user are restricted and there is input validation in `rc.py` to minimize the risk from command injections.  

**NOTE: Command injections into $SSH_ORIGINAL_COMMAND are limited but not eliminated. The RSA keypair and account restrictions minimize the risk but if the RSA keypair is compromised then command injection is possible.**

For more details and to understand the risks please read these sites
* https://security.stackexchange.com/questions/118688/security-of-only-allowing-a-few-vetted-commands-using-ssh-original-command
* https://research.kudelskisecurity.com/2013/05/14/restrict-ssh-logins-to-a-single-command/
* https://binblog.info/2008/10/20/openssh-going-flexible-with-forced-commands/

### Steps to follow
```
echo command=\"/var/lib/automation/rc.py \$SSH_ORIGINAL_COMMAND\",no-port-forwarding,no-X11-forwarding,no-agent-forwarding,no-user-rc $(cat /tmp/otto_rsa.pub) |sudo tee -a /home/ottomate/.ssh/authorized_keys
sudo chown -R ottomate:ottomate /home/ottomate/.ssh
sudo chmod 644 /home/ottomate/.ssh/authorized_keys
```

# Step ??: Remove `/tmp/otto_rsa` and `/tmp/otto_rsa.pub` after saving them somewhere  
```
sudo rm -rf /tmp/otto_*
```

# Step Four: Install CCF-VM Automation Script
The script that enables automation integration to CCF-VM is found in [rc.py](https://github.com/rough007/CCF-VM/blob/automation/scripts/rc.py).  It needs to be placed in `/var/lib/automation/rc.py` and executable by the `ottomate` user.

### Steps to follow
```
wget -O /tmp/rc.py https://raw.githubusercontent.com/rough007/CCF-VM/automation/scripts/rc.py
sudo mkdir -p /var/lib/automation/
sudo mv /tmp/rc.py /var/lib/automation/rc.py
sudo chown root:root /var/lib/automation/rc.py
sudo chmod 755 /var/lib/automation/rc.py
```  

# Step Five: Restricting `sudo` commands
This creates a new group using `visudo` for the `automationadmin` group (which only has `ottomate` as a user). These steps create a new sudo group that doesn't require a second password (since it uses RSA keypair and no password auth is allowed for this user) for specific commands that directly map to those commands allowed in the automation script `rc.py`. These commands are restricted to start/stop/restart specific services and restarting/stopping the server.

**List of services `ottomate` can start/stop/restart**
* elasticsearch
* logstash
* kibana
* timesketch
* cerebro
* redis
* celery

### Steps to follow
```
sudo visudo # This bring up a text editor (defaults to nano in CCF-VM)
```    
Add the following lines directly below: `# See sudoers(5) for more information on "#include" directives:`  
Save the changes and exit file 
```
Cmnd_Alias MYAPP_CMNDS = /bin/systemctl restart timesketch, /bin/systemctl stop timesketch, /bin/systemctl restart elasticsearch, /bin/systemctl stop elasticsearch, /bin/systemctl restart logstash, /bin/systemctl stop logstash, /bin/systemctl restart kibana, /bin/systemctl stop kibana, /bin/systemctl restart celery, /bin/systemctl stop celery, /bin/systemctl restart cerebro, /bin/systemctl stop cerebro, /bin/systemctl restart redis, /bin/systemctl stop redis, /sbin/shutdown -r now, /sbin/shutdown -h now
%automationadmin ALL=(ALL:ALL) NOPASSWD:MYAPP_CMNDS
```  

It should look very similar to the following
```
# See sudoers(5) for more information on "#include" directives:
Cmnd_Alias MYAPP_CMNDS = /bin/systemctl restart timesketch, /bin/systemctl stop timesketch, /bin/sy$
%automationadmin ALL=(ALL:ALL) NOPASSWD:MYAPP_CMNDS


#includedir /etc/sudoers.d
```


# Step Six: Confirming it's working
[Automation: Verify Server Configuration](https://github.com/rough007/CCF-VM/wiki/Automation:-Verify-Server-Configuration)

