These instructions are for the installation of the Ubuntu desktop environment on top of a Skadi Server installation

# System Requirements
These requirements are significantly higher than the server version due to the requirements of running a full desktop on top of the server  

### Machine Specifications
The following are the minimum / recommended configurations to run Skadi Desktop
 * CPU Cores:  6 / 12
 * RAM: 12 GB / 20 GB
 * Disk: 55 GB / 200 GB

Execute the following commands
```
# Download installation script from Skadi GitHub Repo
curl -oL https://raw.githubusercontent.com/orlikoski/Skadi/skadi_2019/scripts/installdesktop.sh

# Execute Script
sudo bash ./installdesktop.sh

# Reboot the server
sudo shutdown -r now
```