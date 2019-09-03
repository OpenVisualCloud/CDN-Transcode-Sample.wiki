

### Start Kubernetes logging & monitoring 
On Kubernetes master node, run below command to start Kubernetes logging & monitoring:
```shell
$ cd deployment/kubernetes/logging\&monitoring/
$ ./start_EFK.sh
```
**Note**: This script must be run as root

### Monitoring Environment ( EFK )
Using Web-browser to access http://IP:Port/api/v1/namespaces/kube-system/services/kibana-logging/proxy/,login Kibana

#### 1. View logs: Management --> Create index pattern --> Discover 

> Select the "Management" in the left menu bar，click "Index patterns" button，start creating index patterns  

<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/menu.png" height="300" />
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/index_pattern.png" height="300"/>
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/timestamp.png" height="300"/>

> Select the "Discover" in the left menu bar,examine the logs  
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/logs.png" height="350">  

***
#### 2. Save logs: Discover --> Save --> Share
> On discover page，click "Save" button to save logs and choose "Share" button to create report
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/save.png" height="150" />

> You can download logs from Management > Kibana > Reporting

***
#### 3. Create visualization：Visualize --> Create new visualization --> Area --> Source
> Select the "Visualize" in the menu bar，start creating your visualization
> Click 'Area'，choose a source,configuration of coordinate axis parameters and running，create visualization success

<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/visualization.png" height="100">
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/choose_source.png" height="100">
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/visual_show.png" height="300">  

***
#### 4. Elasticsearch 
> You can use "Dev Tools" to interacting with ES
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/es.png" height="150"> 

***

