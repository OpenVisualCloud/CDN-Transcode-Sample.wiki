#### Start Kubernetes EFK
On Kubernetes master node, run below command to start Kubernetes EFK:
```shell
$ cd deployment/kubernetes/logging
$ ./start_efk.sh
```
**Note**: This script must be run as root.
##### EFK Deployment
Use Web-browser access IP:Port/api/v1/namespaces/kube-system/services/kibana-logging/proxy/,sign in Kibana.
1. View logs: Management --> Create index pattern --> Discover 
> Select the Management in the left menu bar，Click on the Index patterns button，Start creating index patterns
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/develop/volume/html/image/menu.png" height="200">

<figure class="third">
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/develop/volume/html/image/logstash.png" height="300">

<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/develop/volume/html/image/timestamp.png" height="300">
</figure>

> Select the Discover in the left menu bar,examine the logs;
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/develop/volume/html/image/logs.png" height="450">  

***
2. Save logs: Discover --> Save --> Share
> On discover page，click save button to save logs, and choose share button to create report.
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/develop/volume/html/image/save.png" height="250">
> you can download from Management > Kibana > Reporting.  

***
3. Create visualization
> Select the visualize in the menu bar，Start creating your visualization.
> Click 'Area'，Choose a source,Configuration of coordinate axis parameters and runing，creating visualization success.

<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/develop/volume/html/image/visualization.png" height="200"><IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/develop/volume/html/image/choose_source.png" height="200">

<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/develop/volume/html/image/chat.png" height="300"><IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/develop/volume/html/image/visua_show.png" height="300">  

***
4. Elasticsearch 
> You can use 'Dev Tools' to interacting with ES
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/develop/volume/html/image/es.png" height="300"> 

