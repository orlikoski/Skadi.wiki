### OS Help (and the expected response)
```
~$ ssh -t -i otto_rsa ottomate@localhost os --help
usage: rc.py os [-h]
                [--server {restart,stop} | --service action service_names]

optional arguments:
  -h, --help            show this help message and exit
  --server {restart,stop}
                        Restart or Stop Server
  --service action service_names
                        Control System Services. Actions: 'start' 'stop'
                        'restart'. The service name(s) must be space
                        delimited, if more than one, and Base64 encoded
Connection to localhost closed.
```  

### Stop a Service (and the expected response)
```
~$ ssh -t -i otto_rsa ottomate@localhost os --service stop $(echo timesketch|base64)
Executing Operating System command
Attempting to stop/start/restart a service
WARNING!! This requires sudo privledges and the process will hang if a password is required
WARNING!! It is advised to only use this function with key-pair authentication
Stoping: timesketch
SUCCESS: CCF-VM Automation Engine Completed
Connection to localhost closed.
```
Verify TimeSketch service is stopped
```
~$ systemctl is-active timesketch
inactive
```  
### Start a Service (and the expected response)
```
~$ ssh -t -i otto_rsa ottomate@10.1.0.43 os --service start $(echo timesketch|base64)
Executing Operating System command
Attempting to stop/start/restart a service
WARNING!! This requires sudo privledges and the process will hang if a password is required
WARNING!! It is advised to only use this function with key-pair authentication
Starting / Restarting: timesketch
SUCCESS: CCF-VM Automation Engine Completed
Connection to 10.1.0.43 closed.
```  
Verify TimeSketch service is started
```
~$ systemctl is-active timesketch
active
```

### Restart the server
**WARNING!!! THIS WILL RESTART THE SERVER**
```
~$ ssh -t -i otto_rsa ottomate@10.1.0.43 os --server restart
Executing Operating System command
Attempting to stop or restart the server
WARNING!! There will not be any acknowledgment if this worked due to stopping the server
WARNING!! This requires sudo privledges and the process will hang if a password is required
WARNING!! It is advised to only use this function with key-pair authentication
Attempting to restart the server
sudo shutdown -r now
```

### Stop the server
**WARNING!!! THIS WILL STOP THE SERVER**
```
~$ ssh -t -i otto_rsa ottomate@10.1.0.43 os --server stop
Executing Operating System command
Attempting to stop or restart the server
WARNING!! There will not be any acknowledgment if this worked due to stopping the server
WARNING!! This requires sudo privledges and the process will hang if a password is required
WARNING!! It is advised to only use this function with key-pair authentication
Attempting to restart the server
sudo shutdown -h now
```
