# CDN Transcode Sample Auto Deployment By Use Docker Swarm/Docker-compose Getting Started Guide

   * [Auto deployment by use docker swarm\/docker-compose](#auto-deployment by use docker swarm\/docker-compose)
      * [Start CDN transcode service](#start-cdn-transcode-service)
      * [Playback](#playback)
         * [Web browser playback](#web-browser-playback)
         * [VLC playback](#vlc-playback)


## Auto deployment by use docker swarm/docker-compose 
The auto deploy supports both docker swarm and docker compose. You're recommended to use docker compose in this sample. The auto deploy will deploy the live streaming and VOD services automatically using a default video stream "big buck bunny" as an example. To simply the setup, the original source video content are local content but not streamed from the RTMP streaming server.

**Note**: If you want to use other video clips to try the auto deployment, you can simply copy the clips into <CDN-Transcode-Sample>/volume/video/archive folder, then run below command to generate video clip thumbnails. The transcode service will perform 1:N transcoding for these video clips. It's recommended to use .mp4 video clip files.
```
ffmpeg -i <CDN-Transcode-Sample>/volume/video/archive/<clip_name> -vf "thumbnail,scale=640:360" -frames:v 1 -y <CDN-Transcode-Sample>/volume/video/archive/<clip_name>.png
```
### Start CDN transcode service
Run below steps on CDN-Transcode server to stop/start docker swarm service.

- Initialize docker swarm if you have not
```bash
sudo docker swarm init
```
- Restart docker swarm services
```bash
make stop_docker_swarm
make start_docker_swarm
```
- Restart docker-compose service
```bash
make stop_docker_compose
make start_docker_compose
```
### Playback
#### Web browser playback
Visit https://\<CDN-Transcode Server IP address\>/ using any web browser, you will see the playlist and then click any of the streams in the playlist to playback.
#### VLC playback
You can also use Windows VLC player to playback the HTTPs streams provided by the sample service. A sample [VLC playback script](client/vlc_playback.bat) is provided for this purpose. You may need to change this script to set the IP address and the VLC path in this script.