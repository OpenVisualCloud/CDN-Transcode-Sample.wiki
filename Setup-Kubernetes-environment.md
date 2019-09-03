# Setup Kubernetes environment
## On Ubuntu 18.04 and CentOS 7.6
###  Setup Kubernetes master node
You may need to setup the kubelet proxy on one machine. Below is an example to directly use the host proxy as the kubelet proxy.
```shell
mkdir -p /etc/systemd/system/kubelet.service.d/
printf "[Service]\nEnvironment=\"HTTPS_PROXY=$https_proxy\" \"NO_PROXY=$no_proxy\"\n" | sudo tee /etc/systemd/system/kubelet.service.d/proxy.conf
```
**Note**: These commands must be run as root.

On this machine, run below command to setup Kubernetes master node(treat this machine as Kubernetes master node by default):
```shell
$ script/Kubernetes_setup_master.sh
```
**Note**: This script must be run as root. If there are two or more machines, please copy the Kubernetes join command from console output.

#### Start Kubernetes dashboard
On Kubernetes master node, run below command to start Kubernetes dashboard:
```shell
$ cd deployment/kubernetes/dashboard
$ ./start_dashboard.sh
```
**Note**: This script must be run as root.


#### Start Kubernetes EFK
On Kubernetes master node, run below command to start Kubernetes EFK:
```shell
$ cd deployment/kubernetes/logging
$ ./start_efk.sh
```
**Note**: This script must be run as root
##### EFK Deployment
Using Web-browser to access IP:Port/api/v1/namespaces/kube-system/services/kibana-logging/proxy/,login Kibana

1. View logs: Management --> Create index pattern --> Discover 

> Select the "Management" in the left menu bar，click "Index patterns" button，start creating index patterns  

<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/menu.png" height="300" />
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/index_pattern.png" height="300"/>
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/timestamp.png" height="300"/>

> Select the "Discover" in the left menu bar,examine the logs  
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/logs.png" height="350">  

***
2. Save logs: Discover --> Save --> Share
> On discover page，click "Save" button to save logs and choose "Share" button to create report
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/save.png" height="150" />

> You can download logs from Management > Kibana > Reporting

***
3. Create visualization：Visualize --> Create new visualization --> Area --> Source
> Select the "Visualize" in the menu bar，start creating your visualization
> Click 'Area'，choose a source,configuration of coordinate axis parameters and running，create visualization success

<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/visualization.png" height="100">
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/choose_source.png" height="100">
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/visual_show.png" height="300">  

***
4. Elasticsearch 
> You can use "Dev Tools" to interacting with ES
<IMG src="https://github.com/OpenVisualCloud/CDN-Transcode-Sample/blob/dev_2019q3/volume/html/image/es.png" height="150"> 

***


#### Get admin-user's token
On Kubernetes master node, run below command to get the token
```shell
$ kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep admin-user | awk '{print $1}') | grep token: | awk '{print $2}'
```
**Note**: This command must be run as root.

####  Access dashboard page by web browser
Visit https://\<CDN-Transcode Server IP address\>:8080 using Firefox web browser, you will see the login page and then copy the gotten token to login. 

### Setup Kubernetes slaver node (Optional, only for two or more machines)
You may need to setup the kubelet proxy on these others machines. Below is an example to directly use the host proxy as the kubelet proxy.
```shell
mkdir -p /etc/systemd/system/kubelet.service.d/
printf "[Service]\nEnvironment=\"HTTPS_PROXY=$https_proxy\" \"NO_PROXY=$no_proxy\"\n" | sudo tee /etc/systemd/system/kubelet.service.d/proxy.conf
```
**Note**: These commands must be run as root.

On these others machines, run below command to setup Kubernetes slaver nodes(treat these others machines as Kubernetes slaver nodes by default):
```shell
$ script/Kubernetes_setup_node.sh
```
**Note**: 
- This script must be run as root.
- If there are two or more machines, make sure CDN-Transcode-Sample source code is downloaded and built on all Kubernetes slave nodes

#### Join Kubernetes slaver node
On these others machines, run gotten Kubernetes join command to join Kubernetes slaver nodes.
Note:
- If occured error about hostname, Please according to the error message to modify the hostname.
- Set correct DNS at /etc/resolv.conf

### Check Kubernetes status
On Kubernetes master node, run below command to check Kubernetes status whether they are all ready:
```shell
$ kubectl get nodes
NAME                  STATUS   ROLES    AGE     VERSION
master-node-hostname  Ready    master   6d21h   v1.14.1
slaver-node-hostname  Ready    <none>   6d21h   v1.14.1 (Optional, only for two or more machines)
```

### Setup NFS environment (Make sure CDN-Transcode-Sample source code is downloaded and built on Kubernetes master node)
On Kubernetes master node, run below command to setup NFS:
```shell
$ cd script
$ ./nfs_setup.sh
```
**Note**: 
- Please select "keep the local version currently installed" when install nfs-kernel-server
- If there are two or more machines, make sure NFS server is active on these Kubernetes slaver nodes. If it is inactive please run belows command on all Kubernetes slave nodes  
```shell
On Ubuntu 18.04
$ apt-get install nfs-common
```  
```shell
On CentOS 7.6
$ yum install -y rpcbind nfs-utils
$ systemctl start rpcbind
```
- This script must be run as root.

### Remove the Kubernetes environment
On all machines, run below command to remove Kubernetes:
```shell
$ script/Kubernetes_remove.sh
```
**Note**: This script must be run as root.