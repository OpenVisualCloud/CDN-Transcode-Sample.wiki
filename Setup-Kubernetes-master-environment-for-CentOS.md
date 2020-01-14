Table of Contents
=================

   * [Setup kubelet proxy use the host proxy](#setup-kubelet-proxy-use-the-host-proxy)
   * [Setup Kubernetes master node](#setup-kubernetes-master-node)

## Setup kubelet proxy use the host proxy
```
sudo mkdir -p /etc/systemd/system/kubelet.service.d/
printf "[Service]\nEnvironment=\"HTTPS_PROXY=$https_proxy\" \"NO_PROXY=$no_proxy\"\n" | sudo tee /etc/systemd/system/kubelet.service.d/proxy.conf
```
## Setup Kubernetes master node
```
sudo -E ./script/Kubernetes_setup_master.sh
mkdir -p $HOME/.kube
sudo cp -f /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
export KUBECONFIG=$HOME/.kube/config
kubectl taint nodes --all node-role.kubernetes.io/master-
sudo sed -i '/- kube-apiserver/a\\    - --service-node-port-range=1-65535' /etc/kubernetes/manifests/kube-apiserver.yaml
```
