
## Setup kubelet proxy use the host proxy
```
sudo mkdir -p /etc/systemd/system/kubelet.service.d/
printf "[Service]\nEnvironment=\"HTTPS_PROXY=$https_proxy\" \"NO_PROXY=$no_proxy\"\n" | sudo tee /etc/systemd/system/kubelet.service.d/proxy.conf
```
## Setup Kubernetes master node
```
sudo -E ./script/Kubernetes_setup_master.sh
sudo chown media:media /home/media/.kube/
```
