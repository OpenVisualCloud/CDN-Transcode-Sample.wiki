# Kubernetes deployment on Xeon E3 with Gen GFX
## Enable Intel GPU for kubernetes
### Verify kubelet socket exists in /var/lib/kubelet/device-plugins/ directory
```shell
$ ls /var/lib/kubelet/device-plugins/kubelet.sock
/var/lib/kubelet/device-plugins/kubelet.sock
```
### Build and run intel gpu plugin
```shell
$ script/enable_gpu_plugin.sh
$ /usr/local/go/src/github.com/intel/intel-device-plugins-for-kubernetes/cmd/gpu_plugin/gpu_plugin
GPU device plugin started
Start server for i915 at: /var/lib/kubelet/device-plugins/gpu.intel.com-i915.sock
Device plugin for i915 registered
```
**Note**: This script must be run as root.

### Verify GPU device plugin is registered
```shell
$ kubectl describe node | grep gpu.intel.com
gpu.intel.com/i915:  1
gpu.intel.com/i915:  1
 gpu.intel.com/i915  0          0
```
## Start CDN transcode service
```shell
$ cd build
$ make start_kubernetes
```
**Note**:
- This command must be run as root.
- Make sure Kubenetes is built successfully on all the nodes.

## Playback
### Web browser playback
Visit https://\<CDN-Transcode Server IP address\>/ using web browser, you will see the playlist and then click any of the streams in the playlist to playback.

### VLC playback
You can also use Windows VLC player to playback the HTTPs streams provided by the sample service. please run below commands.
```
vlc https://<CDN-Transcode Server IP address>/hls/big_buck_bunny_1280x720_0/index.m3u8
```