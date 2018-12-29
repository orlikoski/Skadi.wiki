These instructions are for the installation of the Ubuntu desktop environment on top of a Skadi Server installation

# System Requirements
These requirements are significantly higher than the server version due to the requirements of running a full desktop on top of the server  

### Machine Specifications
The following are the minimum / recommended configurations to run Skadi Desktop
 * CPU Cores:  6 / 12
 * RAM: 12 GB / 20 GB
 * Disk: 55 GB / 200 GB

# Installation
Execute the following commands
```
# Install Ubuntu Desktop
sudo apt-get install ubuntu-desktop -y -q

# Reboot the server
sudo shutdown -r now
```

After reboot the default Ubuntu Desktop should be there and log in with the `skadi` user and `skadi` password

# Adding Skadi Desktop Background
If you'd like to use the Skadi Desktop background it can be found [here](https://github.com/orlikoski/Skadi/blob/skadi_2019/objects/images/Background.jpg)

![](https://skadivm.com/objects/images/Background.jpg?)