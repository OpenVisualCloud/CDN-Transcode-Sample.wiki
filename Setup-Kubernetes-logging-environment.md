### Introduction
When running multiple services and applications on a Kubernetes cluster, a centralized, cluster-level logging stack can help you quickly sort through and analyze the heavy volume of log data produced by your Pods. we choosed the one popular centralized logging solution is the Elasticsearch, Fluentd, and Kibana (EFK) stack.

### Architecture
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/kibana/Kubernetes-Logging-Arch.png" height="450">

- Elasticsearch: Elasticsearch is a distributed, RESTful search and analytics engine. In the EFK stack, we use Elasticsearch to store and search the logs forwarded by Fluentd.
- Fluentd: Fluentd is an open source data collector, which lets you unify the data collection. it can be run directly on the host, or in a Docker container. Here we will use a DaemonSet to ensure that Fluentd is running on every node.
- Kibana: Once you have some logs into Elasticsearch, we can add a tool for exploring and analyze them like Kibana.Kibana lets you visualize your Elasticsearch data and navigate the Elastic Stack.

### Starting Kubernetes logging
On Kubernetes master node, run below command to start Kubernetes logging:
```shell
$ cd deployment/kubernetes/logging
$ ./start_logging.sh
```
**Note**: This script must be run as root

### Accessing kibana and Exploring Log Data
Visit `https://<CDN-Transcode Server IP address>:5601` in your web browser. You should see Kibana login page:

#### 1. View logs: Management --> Create index pattern --> Discover 

> In the left-hand navigation bar, select the Management button, then click on Index patterns button, start to define index pattern.

<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/kibana/navigation.png" height="300" />
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/kibana/step_1.png" height="300"/>
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/kibana/step_2.png" height="300"/>

> In the left-hand navigation bar, select the Discover button, see the logs.
 
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/kibana/logs.png" height="350">  

> Select the Filters button, input "kubernetes.pod_name : live-transcode-service-xxxx", click on "Update" to filter logs of "live-transcode-service-xxxx" pod.

 <IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/kibana/filter_log.png" height="200">  

> You can check the detailed log from the filtered log list.

<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/kibana/ffmpeg_log.png" height="400">  

***
#### 2. Save logs: Discover --> Save --> Share
> On discover page, click on "Save" button to save log and choose "Share" button to create report.

<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/kibana/save_log.png" height="150" />

> You can download log from Management --> Kibana --> Reporting

<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/kibana/generate_report.png" height="150" />

***
#### 3. Create visualization：Visualize --> Create new visualization --> Area --> Source
> In the left-hand navigation bar, select the Visualize button, start to create your customized visualization.
> Click on "Area", choose a source, configure the coordinate axis parameters and run it.

<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/kibana/visualization_type.png" height="100">
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/kibana/choose_source.png" height="100">
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/kibana/visualization_show.png" height="300">  

***

