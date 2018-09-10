# Example for VirtualBox deployment of Skadi using Vagrant
## Get Started
  * Install Vagrant on the host machine [Download Link](https://www.vagrantup.com/downloads.html)
  * Install VirtualBox on the host machine [Download Link](https://www.virtualbox.org/wiki/Downloads)

## Configure the Installation
  * Download the [Vagrant](https://github.com/orlikoski/Skadi/tree/master/Vagrant) file and place into a new directory
  ```
mkdir ~/skadi_vagrant # make a working directory
cd ~/skadi_vagrant # move to that working directory
curl -o ~/skadi_vagrant/Vagrantfile https://raw.githubusercontent.com/orlikoski/Skadi/master/Vagrant/Vagrantfile
  ```

## Start the Vagrant version of Skadi
  * All of the configurations for a default run are included in the example
  * The only exposed ports are 22 and 80 (there is a warning for redirecting a port below 1024 but it worked on a Windows 10 host) (let me know if it does cause issues on other OS)
  * Run the following command to start
  ```
cd ~/skadi_vagrant # ensure in the working directory
vagrant init # sets the initial configurations for Vagrant if not already done
vagrant up # starts the VM
  ```

# Accessing the Web UI's
  * The default configuration provided redirects port 80 of the VM to port 80 of the host machine (this is configurable via the Vagrantfile but not work if not port 80 due to how nginx is configured)
  * Open a web browser on the host machine and go to [http:localhost](http:localhost)