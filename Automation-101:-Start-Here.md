# How to integrate CCF-VM with any automation solution
Coming soon



# Follow these installation steps to enable CCF-VM automation integration solution
1. [Automation: Configure CCF VM and Install Automation Script](https://github.com/rough007/CCF-VM/wiki/Automation:-Configure-CCF-VM-and-Install-Automation-Script)
2. [Automation: Verify Server Configuration](https://github.com/rough007/CCF-VM/wiki/Automation:-Verify-Server-Configuration)

Notes:
### Restrict Actions in API  
  * Ensure only approved commands can execute in API  
  * Ensure all commands use absolute paths  

### Restrict Automation User permissions  
* Isolate User by   
  * Group  
  * Login Type (keypair)  
  * Command in Auth Keys file  
* Restrict `sudo` Function
  * Not needed for basics  
  * Allow users ability to choose to enable (with directions)  

