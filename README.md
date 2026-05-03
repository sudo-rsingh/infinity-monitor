# Infinity-Monitor

Tested
------
OS: ArchLinux
Arch: x86
WM: niri

Steps
-----

1. Start a virtual display

```bash
sudo modprobe vkms
```

2. Set config according to client

```
niri msg output Virtual-1 custom-mode 2304x1440@120
niri msg output Virtual-1 scale 1.5
```

3. Start mediamtx server

```bash
sudo systemctl start mediamtx
```

4. Start hosting server

```bash
python -m http.server 8080 --directory <path>
```

5. Start screen streaming

```bash
wf-recorder -r 120 -o Virtual-1 -D -c h264_vaapi -d /dev/dri/renderD128 -p g=120 --muxer=mpegts -f pipe:1 2>/dev/null | ffmpeg -fflags +nobuffer -flags +low_delay -i pipe:0 -c copy -f rtsp -rtsp_transport tcp rtsp://localhost:8554/screen
```

6. View on client device

http://<ip>:8080
