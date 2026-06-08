# Hyperion Cam setup

## Hardware
### Raspberry Pi
The app is tested on a Raspberry Pi 4B 4GB. 1GB RAM should also be enough, but it is not tested.
It should also work on an RPi 5 and probably an RPi 3B.

### Camera modules
I use the RPi Camera Module 3. I recommend using a higher-quality camera with good sensitivity (for low noise) and 60 FPS capability.

## 1) Install Raspberry Pi OS Lite
Use Lite OS because we don't need a GUI and want maximum performance.

1. Flash Raspberry Pi OS Lite 64-bit to the SD card.
2. Boot the Pi and log in.
3. Update packages:
   ```bash
   sudo apt update
   sudo apt full-upgrade -y
   ```

## 2) Performance optimizations

### 2.1 CPU governor: performance (systemd service)
By default, the RPi uses the ondemand governor, which is pretty "aggressive" and can easily cause lags by lowering CPU power.

1. Create the service file:
   ```bash
   sudo nano /etc/systemd/system/set-perf-governor.service
   ```
2. Paste:
   ```ini
   [Unit]
   Description=Set CPU governor to performance
   After=sys-fs-fuse.DEVICE-SERVICES.target

   [Service]
   Type=oneshot
   ExecStart=/bin/bash -c 'for c in /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor; do [ -w "$c" ] && echo performance > "$c"; done'
   RemainAfterExit=true

   [Install]
   WantedBy=multi-user.target
   ```
3. Enable it:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now set-perf-governor.service
   ```

### 2.2 Boot configuration tweaks
Disable unneeded things.

Edit:
```bash
sudo nano /boot/firmware/config.txt
```
Add or set:
```ini
# Disable BT
dtoverlay=disable-bt
# Force maximum CPU frequency all the time (similar to performance governor)
force_turbo=1
core_freq_fixed=1
```
Recommended additional settings (if you are not using these features):
- Disable audio
- Disable display detection
- Disable DRM VC4 V3D
- Set max framebuffers to 0
- Disable UART

### 2.3 Disable background services
```bash
# disable auto-updates
sudo systemctl mask apt-daily-upgrade
sudo systemctl mask apt-daily
sudo systemctl disable apt-daily-upgrade.timer
sudo systemctl disable apt-daily.timer
# disable BT
sudo systemctl disable bluetooth.service
sudo systemctl disable hciuart.service
# disable Modem Manager
sudo systemctl disable ModemManager
```

## 3) Build hyperion-cam

### 3.1 Install dependencies
```bash
sudo apt update
sudo apt install -y \
  build-essential cmake pkg-config \
  libcamera-dev libevent-dev libboost-program-options-dev libopencv-dev
```

Optional but highly recommended (GPU transform support):
```bash
sudo apt install -y libegl1-mesa-dev libgles2-mesa-dev
```

### 3.2 Clone and build
```bash
git clone https://github.com/Benik3/hyperion-cam.git
cd hyperion-cam
mkdir -p Release
cd Release
cmake ..
make -j$(nproc)
```

Executable file:
```
/home/pi/hyperion-cam/Release/hyperion-cam
```

## 4) Install HyperHDR

I recommend using HyperHDR instead of Hyperion because of better performance and features.
https://github.com/awawa-dev/HyperHDR
Hyperion-cam sends frames to HyperHDR, so install and start HyperHDR first.

HyperHDR is available in official APT sources,
or you can download the latest HyperHDR release package for your architecture (ARM64 or ARMHF) from the HyperHDR GitHub Releases page and install it.

## 5) Calibration workflow

The goal is to lock a stable, clean image before sending it to HyperHDR.

### 5.1 Placement
- Place the camera in the desired position and point it at the TV.
- You can simply run hyperion-cam without any arguments, and you should be able to see the picture in the HyperHDR live preview.

### 5.2 Focus
- Use a high-contrast test pattern (e.g., 1_focus.jpg in the project imgs folder).
- Run autofocus once, then lock it manually:
  ```bash
  ./hyperion-cam --autofocus-once
  ```
- Reuse the printed value:
  ```bash
  ./hyperion-cam --focus <value>
  ```

### 5.3 Crop (sensor-level)
1. Use crop helper to visualize sensor area with desired resolution (default is 640x480):
   ```bash
   ./hyperion-cam -f 0.9 --imgout-crophelp /tmp/crop.png -w 640 -h 480
   ```
2. Pick coordinates and set `--crop x,y,width,height`:
   ```bash
  ./hyperion-cam -f 0.9 --crop 1690,1034,1160,742
   ```

### 5.4 Transform (perspective correction)
- Take a helper image using `--imgout` with the previously applied focus/crop.
- Use `--transform` with 4 points:
  ```bash
  ./hyperion-cam -f 0.9 -crop 1690,1034,1160,742 --imgout /tmp/transform.png
  ./hyperion-cam -f 0.9 -crop 1690,1034,1160,742 --transform "x1,y1:x2,y2:x3,y3:x4,y4"
  ```

### 5.5 White balance (WB) + gain
- Make sure you have a correct image from the camera (only the TV screen).
- Use a neutral gray target (you can use 2_grey.png from the imgs folder).
- Run one-shot calibration including focus, crop, and transformation (omitted in the example for clarity):
  ```bash
  ./hyperion-cam --autowb
  ```
- One-shot gain calibration:
  ```bash
  ./hyperion-cam --autogain
  ```
- Or combined WB + gain:
  ```bash
  ./hyperion-cam --autocalib
  ```
- Use the reported values for the camera, e.g.:
  ```bash
  ./hyperion-cam -b 2.632,1.626 -g 1.2
  ```

### 5.6 Saturation
- Use one-shot saturation calibration. As a target, you can use 3_red_saturation.png from the imgs folder.
- Run together with previously achieved settings of course.
  ```bash
  ./hyperion-cam --autosat
  ```
- Use with hyperion-cam:
  ```bash
  ./hyperion-cam  --saturation 0.8
  ```

## 6) Performance tweaking
- For better performance, use --nv12 and a Unix socket with HyperHDR.
- Higher FPS lowers latency but requires more resources. Around 60 FPS is a good spot.

## 7) Run as a service

Create:
```bash
sudo nano /etc/systemd/system/hypercam.service
```

Example service:
```ini
[Unit]
Description=Hyperion camera
After=multi-user.target

[Service]
Type=simple
Restart=always
RestartSec=3
# Allow real-time (SCHED_FIFO) scheduling for lowest jitter.
AmbientCapabilities=CAP_SYS_NICE
LimitRTPRIO=99
ExecStart=/home/rpi/hyperion-cam/Release/hyperion-cam -c /tmp/hyperhdr-domain --nv12 --crop 1690,1034,1160,742 -t 0,26:640,0:0,450:640,480 -b 2.632,1.626 -s 13600 --saturation 0.7383 --focus 0.93

[Install]
WantedBy=multi-user.target
```

> **Real-time scheduling:** hyperion-cam pins its capture/worker threads to dedicated cores and runs them at `SCHED_FIFO` by default for the lowest possible jitter. This requires `CAP_SYS_NICE` — the `AmbientCapabilities=CAP_SYS_NICE` and `LimitRTPRIO=99` lines above grant it (they are also already available if the service runs as root). Without it the app prints one warning and keeps running at normal priority. Use `--no-realtime` to opt out, or `--rt-priority N` to change the priority.

> **Latency-first defaults:** in-flight transform/send work is capped at 1 (`--max-pending-process 1 --max-pending-send 1`), so under momentary load a frame is dropped rather than delaying the next one. The send is fused onto the worker thread and bounded by `--send-timeout-ms` (100 ms). Pass `--max-pending-process 0 --max-pending-send 0` to restore unbounded queueing. See the [usage page](Usage-and-settings.md) for details.

Enable and start:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now hypercam.service
```
