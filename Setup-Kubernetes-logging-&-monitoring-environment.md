### Introduction
When running multiple services and applications on a Kubernetes cluster, a centralized, cluster-level logging stack can help you quickly sort through and analyze the heavy volume of log data produced by your Pods. we choosed the one popular centralized logging solution is the Elasticsearch, Fluentd, and Kibana (EFK) stack.

### Architecture
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/Kubernetes-Logging-And-Monitoring-Arch.png" height="450">

- Elasticsearch: Elasticsearch is a distributed, RESTful search and analytics engine. In the EFK stack, we use Elasticsearch to store and search the logs forwarded by Fluentd.
- Fluentd: Fluentd is an open source data collector, which lets you unify the data collection. it can be run directly on the host, or in a Docker container. Here we will use a DaemonSet to ensure that Fluentd is running on every node.
- Kibana: Once you have some logs into Elasticsearch, we can add a tool for exploring and analyze them like Kibana.Kibana lets you visualize your Elasticsearch data and navigate the Elastic Stack.

### Start Kubernetes logging & monitoring 
On Kubernetes master node, run below command to start Kubernetes logging & monitoring:
```shell
$ cd deployment/kubernetes/logging\&monitoring/
$ ./start_EFK.sh
```
**Note**: This script must be run as root

### Monitoring Environment
Using Web-browser to access http://<CDN-Transcode Server IP address>:8081/api/v1/namespaces/kube-system/services/kibana-logging/proxy/ and login Kibana.

#### 1. View logs: Management --> Create index pattern --> Discover 

> Select the "Management" in the left menu bar, click "Index patterns" button, start to create index patterns. 

<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/menu.png" height="300" />
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/index_pattern.png" height="300"/>
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/timestamp.png" height="300"/>

> Select the "Discover" in the left menu bar, see the logs. 
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/logs.png" height="350">  

> Select the "+ Add filter", "Field" select "kubernetes.pod_name.keyword" , "Operator" select "is", "Value" select "live-transcode-service-0-xxxx-xxxx" , click "Save" to filter logs of "livetranscode-service-0-xxxx-xxxx" pod.
 <IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/filter.png" height="200">  

> You can check the detailed log from the filtered log list.
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/ffmpeg_log.png" height="400">  

***
#### 2. Save logs: Discover --> Save --> Share
> On discover page, click "Save" button to save logs and choose "Share" button to create report.
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/save.png" height="150" />

> You can download logs from Management > Kibana > Reporting

***
#### 3. Create visualization：Visualize --> Create new visualization --> Area --> Source
> Select the "Visualize" in the menu bar, start to create your visualization.
> Click "Area", choose a source, configure the coordinate axis parameters and run it.

<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/visualization.png" height="100">
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/choose_source.png" height="100">
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/visual_show.png" height="300">  

***
#### 4. Elasticsearch 
> You can use "Dev Tools" to interacting with ES.
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/es.png" height="150"> 

***

