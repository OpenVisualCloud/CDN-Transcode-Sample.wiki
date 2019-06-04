
## 1    CDN
### 1.1 Deploy on E5
#### 1.1.1  execute
Use the following commands to start/stop services via kubernetes:
```shell
cd build
make start_kubernetes
```
#### 1.1.2  Playback
##### Web browser playback
Visit https://\<CDN-Transcode Server IP address\>:30443/ using any web browser, you will see the playlist and then click any of the streams in the playlist to playback.

##### VLC playback
You can also use Windows VLC player to playback the HTTPs streams provided by the sample service. please run below commands.
```
vlc https://<CDN-Transcode Server IP address>:30443/hls/big_buck_bunny_1280x720/index.m3u8
```