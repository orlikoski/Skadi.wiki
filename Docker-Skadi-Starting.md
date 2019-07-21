# Example deployment of Skadi onto a system that has Docker and docker-compose installed
This is great for existing systems that already have Docker installed and do not want or need to run a full VM. This is made possible by ensuring all of the configuration files are included in the Skadi git repository itself.  
## Get Started
  * Ensure Docker is installed as well as docker-compose: [How to Install Docker](https://docs.docker.com/v17.12/install/#supported-platforms)

## IMPORTANT
The following ports need to be open and available for Skadi
  * 22 - SSH
  * 80 - Web Portal
  * 5432 - Postgres
  * 9200 - ElasticSearch

## 3 - Easy Steps
Clone the Skadi Git repository  
Navigate to the Skadi/Docker directory
Use the appropriate helper script (Windows Powershell and Bash versions of each)

  * Start Skadi                  | `start_skadi.sh / start_skadi.ps1`
  * Stop Skadi and not lose data | `stop_skadi.sh / stop_skadi.ps1`
  * Reset Skadi, destroy data    | `reset_skadi.sh / reset_skadi.ps1`

## MacOS / Linux Starting Examples
### Starting
```
cd ~
git clone https://github.com/orlikoski/Skadi.git
cd Skadi/Docker
bash start_skadi.
mkdir ~/skadi_server_vagrant # make a working directory
cd ~/skadi_server_vagrant # move to that working directory
curl -o ~/skadi_server_vagrant/Vagrantfile https://raw.githubusercontent.com/orlikoski/Skadi/master/Vagrant/skadi_server/virtualbox/Vagrantfile
```
### Stopping
```

```
### Resetting 
```

```

# Accessing the Web UI's
  * The default configuration provided redirects port 80 of the VM to port 80 of the host machine (this is configurable via the Vagrantfile but not work if not port 80 due to how nginx is configured)
  * For Skadi Server and Desktop open a web browser on the host machine and go to [http://localhost](http://localhost) and Skadi Desktop will open the VM to login with the skadi user with a GUI