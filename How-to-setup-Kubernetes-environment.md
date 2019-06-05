# Setup Kubernetes environment
## On ubuntu (currently only support ubuntu) 
###  Setup Kubernetes master node
On CDN-Transcode Server, run below command to setup Kubernetes master node(treat CDN-Trancode-Server as Kubernetes master node by default):
```shell
$ scripts/Kubernetes_setup_ubuntu_master.sh
```
Note: If you have VCA2, please copy the Kubernetes join command from output message.

#### Start Kubernetes dashboard
On CDN-Transcode Server, run below command to start Kubernetes dashboard:
```shell
$ cd deployment/kubernetes/dashboard
$ ./start_dashboard.sh
$ kubectl proxy
```
#### Get admin-user's token
```shell
$ kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep admin-user | awk '{print $1}') | grep token: | awk '{print $2}'
```
####  Access dashboard page by web browser
Visit http://localhost:8001/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy/ using any web browser on CDN-Transcode Server, you will see the login page and then copy the gotten token to login. 

### Setup Kubernetes slaver node (Optional, only VCA2 needed)
On VCA2, run below command to setup Kubernetes slaver node(treat VCA2 as Kubernetes slaver node by default):
```shell
$ scripts/Kubernetes_setup_ubuntu_node.sh
```
#### Join Kubernetes slaver node
On VCA2, run gotten Kubernetes join command to join Kubernetes slaver node:
Notice:
- If occured error about hostname, Please according to the error message to modify the hostname.
- Set correct DNS at /etc/resolv.conf

### Check Kubernetes status
On CDN-Transcode Server, run below command to check Kubernetes status whether they are all ready:
```shell
$ kubectl get nodes
NAME             STATUS   ROLES    AGE     VERSION
master-hostname  Ready    master   6d21h   v1.14.1
node-hostname    Ready    <none>   6d21h   v1.14.1
```
### Setup NFS environment (Make sure CDN-Transcode-Sample source code is downloaded and built on machine)
If you have VCA2, run below command on CDN-Transcode Server and VCA2:
```shell
$ scripts/nfs_setup_ubuntu.sh
```
### Remove the Kubernetes environment
On CDN-Transcode Server and VCA2, run below command to remove Kubernetes:
```shell
$ scripts/Kubernetes_remove_ubuntu.sh
```