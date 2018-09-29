![](https://www.skadivm.com/objects/images/skadi_header.jpg)  
(pronounced “SKAHD-ee”) is a giantess and goddess of hunting in Norse mythology  
_**Note: Skadi was formerly known as CCF-VM**_  
  
# Use Version 2018.3.x For Now
## Version 2018.4 has been taken offline for now
 - Due to issues with the pip release version of TimeSketch not supporting ELK 6.x I pulled Skadi 2018.4 back and use 2018.3
 - As soon as the pip stable release of TS is available I'll release 2018.4.1
 - This was hard for me to do but having all the components  work out of the box is more important than having ELK 6.x installed

## Purpose
Skadi is a free, open source collection of tools that enables the collection, processing and advanced analysis of forensic artifacts and images. It scales to work effectively on laptops, desktops, servers, the cloud, and can be installed on top of hardened / gold disk images.   

## Skadi Wiki Page
The answers to common questions and information about how to get started with Skadi is stored in the [Skadi Wiki Pages](https://github.com/orlikoski/skadi/wiki).

## Skadi Community
There is a Slack community setup for developers and users of the Skadi ecosystem. It is a safe place to ask questions and share information.  

[Join the Skadi Community Slack](http://skadicommunity.herokuapp.com/)  

## Latest Releases!!
Skadi Server: Headless server ~2GB in size  
 - [OVF Skadi Server 2018.3](https://drive.google.com/open?id=160zmZzR2ULwz3SxLa2d4yZYiSHywuzq_)
 - [Vagrant Skadi Server 2018.3](https://app.vagrantup.com/skadivm/boxes/skadi_server)

Skadi Desktop: Server Features plus Ubuntu 16.04 Default Desktop ~3GB in size
 - [OVF Skadi Desktop 2018.3](https://drive.google.com/open?id=1x1M1-3ShYaKgHnRAbGIJ1CFs010nJ5zB)
 - [Vagrant Skadi Desktop 2018.3](https://app.vagrantup.com/skadivm/boxes/skadi_desktop)

Installers:
 - [Digitally Signed Installer](https://github.com/orlikoski/Skadi/wiki/Installation:-OpenSSL-Signed-Installation-Guide)

[Skadi Portable 2018.3 ISO Image](https://drive.google.com/open?id=1SM-_Z4F-fnctERycEI0R6Hk-F8M7_WZ0): Live Boot ISO that runs Skadi from a USB drive and can install Skadi from USB drive to the host hardware (no networking or virtualization required)

## Skadi Add-on Packs  
Skadi add-on packs are installed on top of the base Skadi VM to provide extra functionality  
*  [Skadi Pack 01: Automation](https://github.com/orlikoski/Skadi/wiki/Skadi-Pack-01:-Automation): Provides two methods of integrating with any Automation tool: gRPC API or using SSH  
*  [Skadi Pack 02: Secure Networking](https://github.com/orlikoski/Skadi/wiki/Skadi-Pack-02:-Secure-Networking): Installs and configures the firewall as well as an authenticated reverse proxy with valid TLS/SSL certificates

## Included Tools with both Desktop and Server
The following tools are combined into one platform that all work together to provide everyone with the ability to collect data, convert the bits and bytes to words and numbers, and analyze the results quickly and easily. All of this enables the ability to rapidly hunt for host based evidence of a malicious activities.

 - Plaso  
 - CDQR  
 - CyLR  
 - Docker  
 - ElasticSearch, Logstash, Kibana (ELK)  
 - Redis  
 - Neo4j  
 - Celery  
 - Cerebro 

# Common Questions  
## What are the recommended system specs?
*  [Recommend System Specs](https://github.com/orlikoski/skadi/wiki/Recommended-System-Specifications)
## How do I get started using Skadi?
*  [Skadi OVF](https://github.com/orlikoski/skadi/wiki/Installation:-Static-OVF-and-GCP-images)
*  [OpenSSL Signed Installation](https://github.com/orlikoski/skadi/wiki/Installation:-OpenSSL-Signed-Installation-Guide)

## How do I access the Skadi?
*  [Finding the IP Address](https://github.com/orlikoski/skadi/wiki/IP-Address)
*  [Accessing Web Interfaces](https://github.com/orlikoski/skadi/wiki/Accessing-Web-Interfaces)

## Help! Networking isn't working. What do I do?
*  [Common Networking Troubleshooting](https://github.com/orlikoski/Skadi/wiki/Common-Networking-Troubleshooting)

## How do I Login?
*  [Here are the credentials](https://github.com/orlikoski/skadi/wiki/Credentials)

## How do I use Skadi to collect, process and review data (turn bits and bytes into words and numbers)?
*  [Tips for Collection, Processing and Analysis](https://github.com/orlikoski/skadi/wiki/Analyzing-Data-in-Three-Easy-Steps)

## Are there any talks to listen to or slides to read about Skadi?
*  All of the talks and videos about Skadi (formerly CCF-VM) are listed on the [main page](https://www.skadivm.com) under `Videos and Media`

## How do I get started with GCP?
*  [Start Using GCP Guide](https://github.com/orlikoski/skadi/wiki/Start-Using-Google-Cloud-Project-(GCP))
