### CPU resources for SVT

Resoluction|SVT-HEVC|SVT-AV1
-|-|-
856x480|3|7
1280x720|4|10
1920x1080|7|17
2560x1440|9|25

**Note**: The above table specifies how much of the available CPU resources a container can use. For instance, if the host machine has two CPUs and you set "1.5", the container is guaranteed at most one and a half of the CPUs.

### Memory resources for SVT

Resoluction|SVT-HEVC|SVT-AV1
-|-|-
856x480|475|2916
1280x720|712|4148
1920x1080|1238|6888
2560x1440|2492|10254

**Note**: The above table specifies how much of the available memory resources a container can use. **The Unit is MiB**.