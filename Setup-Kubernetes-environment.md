# Setup Kubernetes environment
## On ubuntu (currently only support ubuntu) 
###  Setup Kubernetes master node
You may need to setup the kubelet proxy on CDN-Transcode Server. Below is an example to directly use the host proxy as the kubelet proxy.
```shell
mkdir -p /etc/systemd/system/kubelet.service.d/
printf "[Service]\nEnvironment=\"HTTPS_PROXY=$https_proxy\" \"NO_PROXY=$no_proxy\"\n" | sudo tee /etc/systemd/system/kubelet.service.d/proxy.conf
systemctl daemon-reload
systemctl restart kubelet
```
On CDN-Transcode Server, run below command to setup Kubernetes master node(treat CDN-Trancode-Server as Kubernetes master node by default):
```shell
$ script/Kubernetes_setup_ubuntu_master.sh
```
Note: If you have VCA2, please copy the Kubernetes join command from output message.

#### Start Kubernetes dashboard
On CDN-Transcode Server, run below command to start Kubernetes dashboard:
```shell
$ cd deployment/kubernetes/dashboard
$ ./start_dashboard.sh
```
#### Get admin-user's token
On CDN-Transcode Server, run below command to get the token
```shell
$ kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep admin-user | awk '{print $1}') | grep token: | awk '{print $2}'
```
####  Access dashboard page by web browser
Visit https://\<CDN-Transcode Server IP address\>:8080 using Firefox web browser, you will see the login page and then copy the gotten token to login. 

### Setup Kubernetes slaver node (Optional, only VCA2 needed)
You may need to setup the kubelet proxy on VCA2. Below is an example to directly use the host proxy as the kubelet proxy.
```shell
mkdir -p /etc/systemd/system/kubelet.service.d/
printf "[Service]\nEnvironment=\"HTTPS_PROXY=$https_proxy\" \"NO_PROXY=$no_proxy\"\n" | sudo tee /etc/systemd/system/kubelet.service.d/proxy.conf
systemctl daemon-reload
systemctl restart kubelet
```
On VCA2, run below command to setup Kubernetes slaver node(treat VCA2 as Kubernetes slaver node by default):
```shell
$ script/Kubernetes_setup_ubuntu_node.sh
```
#### Join Kubernetes slaver node
On VCA2, run gotten Kubernetes join command to join Kubernetes slaver node:
Note:
- If occured error about hostname, Please according to the error message to modify the hostname.
- Set correct DNS at /etc/resolv.conf

### Check Kubernetes status
On CDN-Transcode Server, run below command to check Kubernetes status whether they are all ready:
```shell
$ kubectl get nodes
NAME                  STATUS   ROLES    AGE     VERSION
master-node-hostname  Ready    master   6d21h   v1.14.1
slaver-node-hostname  Ready    <none>   6d21h   v1.14.1 (Optional, only VCA2 needed)
```
### Setup NFS environment (Make sure CDN-Transcode-Sample source code is downloaded and built on machine)
On CDN-Transcode Server, run below command to setup NFS:
```shell
$ script/nfs_setup_ubuntu.sh
```
Note: 
- Please select "keep the local version currently installed" when install nfs-kernel-server
- If you have VCA2, make sure NFS server is active on VCA2

### Remove the Kubernetes environment
On CDN-Transcode Server and VCA2, run below command to remove Kubernetes:
```shell
$ script/Kubernetes_remove_ubuntu.sh
```