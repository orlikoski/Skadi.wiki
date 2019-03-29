__Step 1 (optional):__  Remove Plaso and TimeSketch and `/usr/bin/local/cdqr.py` from the host OS as they are no longer used  
```
sudo apt remove -y plaso-data plaso-tools
sudo -H pip uninstall timesketch -y
sudo rm /usr/local/bin/cdqr.py
```
__Step 2:__ Download the latest docker-compose.yml file and rebuild
```
cd /opt/Skadi/Docker
docker-compose down
sudo curl -O /opt/Skadi/Docker/docker-compose.yml https://raw.githubusercontent.com/orlikoski/Skadi/master/Docker/docker-compose.yml
echo HEAP_SIZE=1g | sudo tee -a /opt/Skadi/Docker/.env
docker-compose up -d
```
__Step 3:__ Update TimeSketch config file to newer format
```
 sudo sed -i "s/u'/'/g" /etc/timesketch.conf
 sudo sed -i s/NEO4J_PASSWORD =.*^/NEO4J_PASSWORD = ''/g /etc/timesketch.conf
 sudo sed -i s"/NEO4J_PASSWORD =.*/NEO4J_PASSWORD = \'\'"/g /etc/timesketch.conf
```  
__Step 4:__ Keep Postgres v10 to preserve data
```
sudo sed -i "s/postgres:11/postgres:10/g" /opt/Skadi/Docker/docker-compose.yml
``` 

__Step 5:__ Install CDQR Docker and the CDQR Docker helper script
```
docker pull aorlikoski/cdqr:4.4.0
sudo curl -o /usr/local/bin/cdqr https://raw.githubusercontent.com/orlikoski/CDQR/master/Docker/cdqr
sudo chmod +x /usr/local/bin/cdqr
```

Back up everything you really want to keep before doing this. The data should persist in the data volumes Skadi uses but accidents happen. __It might take a while to download all of the new docker containers required.__