# Skadi Desktop Instructions
 - Log into Desktop of `Skadi Desktop` and open `Firefox`  
 - Click on the respective bookmarks in the bookmark bar for  
    - Kibana
    - TimeSketch
    - Cerebro

# Skadi Server Instructions  
### Base OVF (Default settings)
**Note: This is not recommended for Cloud instances or anything that is accessed through the internet**
*  Access Kibana instance: 
    *  http://\<Skadi IP address or localhost\>:5601
*  Access TimeSketch instance: 
    *  http://\<Skadi IP address or localhost\>:5000
*  Access Cerebro (ElasticSearch management instance): 
    *  http://\<Skadi IP address or localhost\>:9000

### Base OVF with [Skadi Pack 02: Secure Networking](https://github.com/orlikoski/Skadi/wiki/Skadi-Pack-02:-Secure-Networking) (Secured with unique username and passwords)
**Note: `your-domain.com` is the same as entered when setting up [Secure Networking Pack](https://github.com/orlikoski/Skadi/wiki/Skadi-Pack-02:-Secure-Networking) was run. If no domain was selected, use the IP address to the Skadi server. The `Secure` tag is for those that were able to implement full TLS/SSL encryption**
*  Access TimeSketch instance: 
    *  Secure  : `https://<your-domain.com or IP address>\`
    *  Unsecure: `http://<your-domain.com or IP address>\`
*  Access Kibana instance: 
    *  Secure  : `https://<your-domain.com or IP address>\kibana`
    *  Unsecure: `http://<your-domain.com or IP address>\kibana`
*  Access Cerebro (ElasticSearch management instance): 
    *  Secure  : `https://<your-domain.com or IP address>\cerebro`
    *  Unsecure: `http://<your-domain.com or IP address>\cerebro`  