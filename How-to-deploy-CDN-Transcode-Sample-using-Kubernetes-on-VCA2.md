
## 1    VCA
### 1.1 Check the list for image
```shell
$ vcactl blockio list
 Card   Cpu      Name     State     Mode  Size(MB) FilePath
------------------------------------------------------------
    0     0   vcablk0    active       RW     30720 /home/media/disk/home/media/vca/vca_disk30_reference_k4.19_ubuntu18.04_5.7.1-0.vcad
```
### 1.2 Get node IP
```shell
$ vcactl network ip
Card 0 Cpu 0:
172.31.1.1
```
### 1.3 Set up Network
```shell
$ ./enable_nat.sh
$ cat /home/media/disk/home/media/vca/enable_nat.sh
#!/bin/bash
sysctl -w net.ipv4.ip_forward=1
[ ${UID} -ne 0 ] && echo "Please run as root!!" && exit 1
for (( i=1; i<=6; i++))
do
    iptables -t nat -A POSTROUTING -s 172.31.$i.0/24 -d 0/0 -j MASQUERADE
    iptables -I FORWARD -j ACCEPT -i eth$(($i - 1))
    iptables -I FORWARD -j ACCEPT -o eth$(($i - 1))
done
echo "Done"
```
### 1.4 Modify node name
```shell
$ vcactl config 0 0 node-name vca-node00-k8s
```
### 1.5 Reboot node
```shell
$ vcactl boot 0 0 vcablk0
$ vcactl status
Card: 0 Cpu: 0 STATE: net_device_ready
```
### 1.6 Login to node 00
```shell
$ ssh root@172.31.1.1
root@vca-node00-k8s:~# 
```

## 2    K8S
### 2.1 Docker (installed both E5 and E3)
#### 2.1.1  Install pacakages
```shell
$ apt-get update
$ apt-get install apt-transport-https ca-certificates curl software-properties-common -y
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
$ apt-key fingerprint 0EBFCD88
pub   4096R/0EBFCD88 2017-02-22
      Key fingerprint = 9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88
uid                  Docker Release (CE deb) <docker@docker.com>
sub   4096R/F273FCD8 2017-02-22
$ add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
$ apt-get update
$ apt-get install docker-ce -y
```
#### 2.1.2  Set proxy
```shell
$ mkdir -p /etc/systemd/system/docker.service.d/
$ cat <<EOF > /etc/systemd/system/docker.service.d/proxy.conf
[Service]
Environment="HTTP_PROXY=http://child-prc.intel.com:913"
Environment="HTTPS_PROXY=http://child-prc.intel.com:913"
EOF
$ systemctl daemon-reload
$ systemctl restart docker

```
### 2.2 Kubeadm
#### 2.2.1  Install package (installed both E5 and E3)
```shell
$ apt-get update && apt-get install -y apt-transport-https curl
$ curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
$ cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF
$ apt-get update
$ apt-get install -y kubelet kubeadm kubectl
$ apt-mark hold kubelet kubeadm kubectl
$ systemctl enable --now kubelet
$ systemctl start kubelet
```
#### 2.2.2  Configure file (installed both E5 and E3)
```shell
$ modprobe br_netfilter
$ cat <<EOF >  /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
$ sysctl --system
```
#### 2.2.3  Set proxy (installed both E5 and E3)
```shell
$ mkdir -p /etc/systemd/system/kubelet.service.d/
$ cat <<EOF > /etc/systemd/system/kubelet.service.d/proxy.conf
[Service]
Environment="HTTP_PROXY=http://child-prc.intel.com:913"
Environment="HTTPS_PROXY=http://child-prc.intel.com:913"
EOF
$ systemctl daemon-reload
$ systemctl restart kubelet
```
### 2.3 Init on master (E5)
```shell
$ kubeadm init --cri-socket /run/containerd/containerd.sock --pod-network-cidr=10.244.0.0/16
$ mkdir -p $HOME/.kube
$ cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
$ chown $(id -u):$(id -g) $HOME/.kube/config
$ export KUBECONFIG=/etc/kubernetes/admin.conf
$ kubectl taint nodes --all node-role.kubernetes.io/master-
$ kubectl apply -f kube-flannel-cri.yaml
```
### 2.4 Join on node
Please replace follow with correct command which is outputted by ‘kubeadm init’ (Chapter 2.3)
```shell
$ kubeadm join 10.67.116.201:6443 --token 2ua9p6.wzwpqhff5a3xupu6 \
--discovery-token-ca-cert-hash sha256:de7bfedccdf99e9aed0af2197d82aa890d20af6e70fe315339c05560cf200a60
```
### 2.5 Check k8s on master
```shell
$ kubectl get nodes
NAME             STATUS   ROLES    AGE     VERSION
media-s2600wft   Ready    master   6d21h   v1.14.1
vca-node00-k8s   Ready    <none>   6d21h   v1.14.1
```

### 2.6 Enable Intel GPU for k8s (on E3)
#### 2.6.1  Verify kubelet socket exists in /var/lib/kubelet/device-plugins/ directory
```shell
$ ls /var/lib/kubelet/device-plugins/kubelet.sock
/var/lib/kubelet/device-plugins/kubelet.sock
```
#### 2.6.2  Set up Go environment
```shell
$ wget https://dl.google.com/go/go1.11.2.linux-amd64.tar.gz
$ tar -C /usr/local -xzf go1.11.2.linux-amd64.tar.gz
$ export PATH=$PATH:/usr/local/go/bin
$ go version
go version go1.11.2 linux/amd64
```
#### 2.6.3  Get source code
```shell
$ mkdir -p /usr/local/go/src/github.com/intel
$ cd /usr/local/go/src/github.com/intel
$ git clone https://github.com/intel/intel-device-plugins-for-kubernetes.git
```
#### 2.6.4  Build and run intel gpu plugin
```shell
$ cd intel-device-plugins-for-kubernetes
$ make
$./cmd/gpu_plugin/gpu_plugin
GPU device plugin started
Start server for i915 at: /var/lib/kubelet/device-plugins/gpu.intel.com-i915.sock
Device plugin for i915 registered
```
#### 2.6.5  Verify GPU device plugin is registered on master (E5)
```shell
$ kubectl describe node | grep gpu.intel.com
gpu.intel.com/i915:  1
gpu.intel.com/i915:  1
```
### 2.7 Create Pod on master (for test)
```shell
$ kubectl apply -f nginx-untrusted.yaml
```
### 2.8 Reset kubeadm on master and nodes (execute this step if need reset)
```shell
$ kubeadm reset
$ iptables -F && iptables -t nat -F && iptables -t mangle -F && iptables -X
```

## 3    CDN
### 3.1 Path of streams and yamls
Can copy from 10.67.116.201
- Streams:
/home/media/CDN-Transcode-Sample/volume/video/archive
- Yamls:
/home/media/demo
### 3.2 Install NFS
```shell
$ apt-get install nfs-kernel-server
$ /etc/init.d/nfs-kernel-server start
$ vim /etc/exports #add follow 3 lines
/home/media/CDN-Transcode-Sample/volume/video/archive *(rw,sync,no_root_squash,no_all_squash,no_subtree_check)
/home/media/CDN-Transcode-Sample/volume/video/dash *(rw,sync,no_root_squash,no_all_squash,no_subtree_check)
/home/media/CDN-Transcode-Sample/volume/video/hls *(rw,sync,no_root_squash,no_all_squash,no_subtree_check)
```
### 3.3 Deploy on E5
#### 3.3.1  execute
```shell
$ kubectl apply -f demo/
```
#### 3.3.2  Check VOD
- Open with Firefox and click the stream shortcut
https://127.0.0.1:30443/
#### 3.3.3  Check Live
- Open with VLC
https://10.67.116.201:30443/hls/big_buck_bunny_1920x1080/index.m3u8

## 4    Dashboard
### 4.1 Start Dashboard on master
```shell
$ kubectl apply -f kubernetes-dashboard.yaml
$ kubectl apply -f kubernetes-dashboard-sa.yaml
$ kubectl apply -f kubernetes-dashboard-clusterrolebinding.yaml
$ kubectl proxy
```
### 4.2 Visit by Web browser
#### 4.2.1  Address
- Open with Firefox
http://localhost:8001/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy/
#### 4.2.2  Sign in with token then display the dashboard
```shell
$ kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep admin-user | awk '{print $1}') | grep token: | awk '{print $2}'
```
the token is like:

```shell
eyJhbGciOiJSUzI1NiIsImtpZCI6IiJ9.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJrdWJlLXN5c3RlbSIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VjcmV0Lm5hbWUiOiJhZG1pbi11c2VyLXRva2VuLWxuc2p6Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZXJ2aWNlLWFjY291bnQubmFtZSI6ImFkbWluLXVzZXIiLCJrdWJlcm5ldGVzLmlvL3NlcnZpY2VhY2NvdW50L3NlcnZpY2UtYWNjb3VudC51aWQiOiJmNzJjMDNkNS01ZjVhLTExZTktYTI2MC0wMGEwYTU5M2IyYTciLCJzdWIiOiJzeXN0ZW06c2VydmljZWFjY291bnQ6a3ViZS1zeXN0ZW06YWRtaW4tdXNlciJ9.sHN_V_fZm8fj3OuwzMqAD1GJnffbNbE6SIsBHeFEZmDu9irsF3vnCWQeHFDHNQg66YbpK_j6iLts42GXrJ6QvpAahM-Lqt862PhR06UXJhVROgG-KAQ2qpOxj9f5VKOKfWHG8OOMknRu871Zgc1PQMpYYefpLvFHcP6eQIbDFWq-JwVQTQS3Jjn_cNbamxkU01JY9JLS9AmfuQUfErmzAmWCqC9fWAXH-5A4EV9L2hDPFIvh1cLX-XURTMFeNbHBqv5n2n31rkzWKCP0C3aduAfzRp3UV2-Tt6b1aGgplaEWE0WgG4Q4j_WWD8Mq1W7CoUhTuFlLjfucTv4Q9U44gQScreenshort
```
