Table of Contents
=================

   * [Setup kubelet proxy use the host proxy](#setup-kubelet-proxy-use-the-host-proxy)
   * [Setup Kubernetes slave node](#setup-kubernetes-slave-node)
   * [Join slave node into master node](#join-slave-node-into-master-node)
   * [Install the NFS server](#install-the-nfs-server)
      * [Install the NFS Kernel Server on Ubuntu](#install-the-nfs-kernel-server-on-ubuntu)
      * [Install the NFS Kernel Server on CentOS](#install-the-nfs-kernel-server-on-centos)

## Setup kubelet proxy use the host proxy
```
sudo mkdir -p /etc/systemd/system/kubelet.service.d/
printf "[Service]\nEnvironment=\"HTTPS_PROXY=$https_proxy\" \"NO_PROXY=$no_proxy\"\n" | sudo tee /etc/systemd/system/kubelet.service.d/proxy.conf
sudo systemctl daemon-reload
```
## Setup Kubernetes slave node
```
sudo -E ./script/Kubernetes_setup_node.sh
sudo systemctl restart docker
sudo systemctl restart kubelet
```
## Join slave node into master node
Run below command on master node console to generate kubeadm join command
```
sudo kubeadm token generate
sudo kubeadm token create <generated-token> --print-join-command --ttl=0 | grep "kubeadm join"
```
then run the above generated kubeadm join command on slave node console

**NOTE**: please make sure the Kubernetes master environment is ready.
